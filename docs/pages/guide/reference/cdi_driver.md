<!--
SPDX-FileCopyrightText: 2026 UnionTech Software Technology Co., Ltd.

SPDX-License-Identifier: LGPL-3.0-or-later
-->

# 显卡驱动 CDI 适配指南

如意玲珑应用的运行容器与宿主机环境隔离，显卡等硬件设备需要通过受控方式注入容器。除[驱动程序](./driver.md)介绍的扩展（Extension）方式外，驱动厂商还可以采用 CDI（Container Device Interface）方案：以标准化的描述文件声明设备及其注入细节，由玲珑在应用运行时按需加入容器。

适配 CDI 方案的整体流程：

1. 驱动包提供 CDI 规范生成工具，根据当前设备状态生成规范文件和玲珑配置。
2. 驱动包安装 systemd 服务，在开机时生成基线配置，并在驱动文件更新、配置生成工具更新和设备热插拔等时机按需重新生成。
3. 设备移除、更换或驱动卸载时，同步移除或重建相关配置，避免残留引用导致应用无法启动。

## CDI 标准简介

CDI（Container Device Interface，容器设备接口）是社区制定的容器设备接入标准，已被主流容器运行时广泛支持。规范详情见 [container-device-interface](https://github.com/cncf-tags/container-device-interface)。

CDI 的核心思想：

- 驱动厂商以 JSON 或 YAML 文件描述一类设备，包括设备节点、挂载和环境变量等注入细节。
- 规范文件存放在 `/etc/cdi` 和 `/var/run/cdi` 目录（`/var/run` 通常为 tmpfs，重启后内容丢失，持久化文件建议写入 `/etc/cdi`），文件名以 `.json`、`.yaml` 或 `.yml` 结尾。
- 每个规范文件通过 `kind` 声明设备类别，格式为 `<vendor>/<class>`，例如 `nvidia.com/gpu`，其中 `vendor` 需为合法的 DNS 域名。
- 规范中的设备通过完整名称引用，格式为 `<kind>=<设备名>`，例如 `nvidia.com/gpu=gpu0`。
- 容器运行时按规范注入设备，无需理解每种硬件的节点规则。

对显卡驱动而言，CDI 方案的优势：

- 驱动包只需维护描述文件，无需修改应用或玲珑本体。
- 设备热插拔、更换后只需更新描述文件，玲珑在下次运行应用时自动采用。
- 玲珑容器以非特权用户运行，设备节点的可见性与权限通过规范文件和宿主机 udev 规则统一控制。

## 玲珑配置中 devices 的启用规则

`ll-cli` 运行时配置中的 `devices` 字段用于选择通过 CDI 加入容器的设备。配置的完整说明见 [`ll-cli` 运行时配置](../extra/runtime_config.md)，适配驱动时需关注以下规则：

| 规则 | 说明 |
| --- | --- |
| 配置格式 | 字符串数组，每项为 `<vendor>/<class>=<设备名>`，例如 `vendor.example/gpu=gpu0` |
| 配置位置 | 系统级 `/etc/linglong/`，用户级 `$XDG_CONFIG_HOME/linglong/`；推荐写入系统级配置目录中驱动自己的 `config.d/*.json` |
| 设备校验 | 设备必须存在于 `ll-cli` 能发现的 CDI 规范中，否则应用运行会失败 |

需要特别注意：显式引用不存在设备的配置会导致应用运行失败。若将设备引用写入系统级全局配置（如 `/etc/linglong/config.d/`），则设备移除后所有应用的启动都会受影响。因此适配方必须保证配置与设备状态同步，下文的生成程序会在检测不到设备时移除相关配置。

## 生成示例：CDI 规范与玲珑配置

### 手工编写示例

假设厂商 PCI Vendor ID 为 `0x1234`，设备类别为 `vendor.example/gpu`。CDI 规范文件 `/etc/cdi/vendor-gpu.yaml`：

```yaml
cdiVersion: 0.6.0
kind: vendor.example/gpu
devices:
  - name: gpu0
    containerEdits:
      deviceNodes:
        - path: /dev/dri/card0
        - path: /dev/dri/renderD128
        - path: /dev/vendor/control
containerEdits:
  env:
    - VENDOR_GPU_RUNTIME=1
  mounts:
    - hostPath: /usr/lib/vendor-gpu
      containerPath: /usr/lib/vendor-gpu
      type: bind
      options: [ro]
```

主要字段说明：

| 字段 | 说明 |
| --- | --- |
| `cdiVersion` | CDI 规范版本，当前推荐 `0.6.0` |
| `kind` | 设备类别，格式 `<vendor>/<class>`，需与玲珑配置中的设备引用一致 |
| `devices[].name` | 设备名，与 `kind` 组成完整引用名，如 `vendor.example/gpu=gpu0` |
| `devices[].containerEdits.deviceNodes` | 该设备注入容器的设备节点，`path` 为宿主机节点路径 |
| `containerEdits` | 规范级编辑项，对该文件中所有设备生效，可声明 `env`、`deviceNodes`、`mounts` 等 |

对应的玲珑配置写入 `/etc/linglong/config.d/30-vendor-gpu.json`（系统级全局，对所有应用生效）：

```json
{
  "devices": [
    "vendor.example/gpu=gpu0"
  ]
}
```

### 自动生成

手工编写的文件无法感知设备变化。推荐在驱动包中提供配置生成程序（如 `/usr/bin/vendor-gpu-cdi-generate`），每次触发时按当前设备状态全量重建或移除两个文件。要点：

- 通过 `/sys/class/drm/*/device/vendor` 过滤**本厂商或者当前驱动支持**的 DRM 设备节点。
- 检测不到本厂商设备时，**移除 CDI 规范与玲珑配置，避免残留引用**。
- 保持玲珑配置、CDI 规范与当前设备、驱动状态一致。

生成程序伪代码：

```text
main:
    # 1. 枚举设备：扫描本驱动支持的硬件（如通过 /sys/class/drm/*/device/vendor
    #    过滤本厂商的 DRM 设备节点），得到设备节点列表
    nodes = 枚举本驱动支持的设备节点()

    # 2. 无设备时清理：移除 CDI 规范与玲珑配置并退出，
    #    避免玲珑配置残留对不存在设备的引用
    if nodes 为空:
        移除规范文件和玲珑配置文件
        return

    # 3. 生成 CDI 规范：按设备节点列表构建 devices 与 containerEdits，
    #    包括设备节点、环境变量、驱动库挂载等注入细节
    规范 = 构建 CDI 规范(kind, nodes, 环境变量, 挂载)

    # 4. 生成玲珑配置：devices 列表中每项为 <kind>=<设备名>，
    #    设备名与规范中的 devices[].name 一致
    玲珑配置 = 构建 devices 列表(规范中的设备名)
```

生成程序以 `0755` 权限安装，必须保证幂等：无论由何种事件触发，都按当前设备与驱动状态全量重建或移除文件。多卡、多节点等复杂拓扑建议在厂商工具中按 PCI 对应关系精确生成，伪代码仅演示通用流程。

### 按需触发

生成程序由 systemd 服务（oneshot 类型）执行，在开机时生成基线配置，并在各类变化时机按需重新运行：

```ini
# /usr/lib/systemd/system/vendor-gpu-cdi.service
[Unit]
Description=生成并维护厂商 GPU 的 CDI 规范与玲珑配置
After=systemd-modules-load.service local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/bin/vendor-gpu-cdi-generate

[Install]
WantedBy=multi-user.target
```

#### 自动触发

当驱动文件变化、规范生成工具更新或设备发生变化时，需要重新运行生成程序。可以使用 systemd path 单元监听相应路径并自动重新运行服务，使 CDI 规范与玲珑配置始终与当前设备、驱动状态一致。一般可以监听的路径包括：

- **设备目录**（如 `/dev/dri`）：目录内容变化（设备节点的创建、删除）均会触发，覆盖设备热插拔、更换和数量变化。
- **驱动文件与生成工具**（如 `/usr/lib/vendor-gpu`、`/usr/bin/vendor-gpu-cdi-generate`）：覆盖驱动库或工具自身被升级、替换的情况。

```ini
# /usr/lib/systemd/system/vendor-gpu-cdi.path
[Unit]
Description=监听设备与驱动文件变化并刷新 CDI 规范

[Path]
PathChanged=/dev/dri
PathChanged=/usr/lib/vendor-gpu
PathChanged=/usr/bin/vendor-gpu-cdi-generate
Unit=vendor-gpu-cdi.service

[Install]
WantedBy=multi-user.target
```

#### 驱动包安装时触发

驱动文件、配置生成工具的更新通常发生在驱动包升级时。同一驱动包内，单元的启用与刷新统一由安装钩子完成，无需等待 path 监听发现文件变化：

```bash
# deb 的 postinst / rpm 的 %post
systemctl daemon-reload
systemctl enable --now vendor-gpu-cdi.path vendor-gpu-cdi.service
```

## 设备更改与卸载时的配置移除

### 设备热插拔与更换

设备被拔出、更换或数量减少时，path 单元触发服务，生成程序会：

- 设备全部消失：移除 `/etc/cdi/vendor-gpu.yaml` 与 `/etc/linglong/config.d/30-vendor-gpu.json`，应用不再引用不存在的设备。
- 设备更换或数量变化：全量重建规范与配置，保证 `gpu0`、`gpu1` 等引用始终与实际设备一致。

配置变更只对之后启动的应用生效，验证前应先退出已有应用实例。

### 驱动包卸载

驱动包的卸载钩子（deb 的 `prerm`/`postrm`，rpm 的 `%preun`/`%postun`）应停止并禁用按需触发的监听与服务，清理已生成的文件后重载单元定义：

```bash
systemctl disable --now vendor-gpu-cdi.path vendor-gpu-cdi.service
rm -f /etc/cdi/vendor-gpu.yaml /etc/linglong/config.d/30-vendor-gpu.json
systemctl daemon-reload
```

若规范文件写入了 `/var/run/cdi` 等临时目录，重启后自然消失；写入 `/etc/cdi` 的文件必须在卸载时显式移除。

## 验证与排查

排查整体思路：先确认生成程序输出了正确且与当前设备、驱动状态一致的文件，再验证玲珑能否发现并注入设备，最后排除残留配置的干扰。

### 前置检查

```bash
# 查看生成程序执行日志，确认最近一次触发时间与执行结果
journalctl -u vendor-gpu-cdi.service

# 查看 path 单元日志，确认监听是否正常、事件是否触发
journalctl -u vendor-gpu-cdi.path

# 检查玲珑配置 JSON 语法
jq empty /etc/linglong/config.d/30-vendor-gpu.json

# 确认 CDI 规范存在且设备引用与玲珑配置一致
cat /etc/cdi/vendor-gpu.yaml
cat /etc/linglong/config.d/30-vendor-gpu.json
```

### 验证设备注入

```bash
# 通过命令行一次性指定设备，验证规范是否有效；成功说明 CDI 侧无问题
ll-cli run --device vendor.example/gpu=gpu0 org.example.demo

# 在容器环境中确认设备节点已注入
ll-cli run org.example.demo -- ls /dev/dri

# 确认驱动库挂载与环境变量已进入容器环境
ll-cli run org.example.demo -- env | grep VENDOR_GPU_RUNTIME

# 进入容器环境排查
ll-cli run org.example.demo -- bash
```

### 常见问题

- CDI 配置格式错误、路径错误
- CDI 中描述的文件/设备不存在或发生变化
- 玲珑配置格式错误、路径错误
- 残留配置

自动刷新由 systemd 管理，触发规则如下：

| 触发条件 | 刷新范围 |
| --- | --- |
| 系统开机 | 全部源配置 |
| `/etc/linglong/cdi-drv/` 中的源配置新增、修改或删除 | 全部源配置 |
| 某个配置的 `watchPathChanged` 依赖变化 | 仅该配置 |
| 提交刷新请求 | 请求指定的全部或单个配置 |

启用开机刷新、配置目录监听和请求自动处理：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ll-cdi-drv-config.path ll-cdi-drv-refresh.path ll-cdi-drv-config.service
```

`watchPathChanged` 对应的监听在配置刷新时同步并启动，无需逐个手动启用。设备新增、移除或更换后，需要管理员手动刷新，或由外部事件源提交请求。

项目的 `91-linglong.preset` 声明了这三个入口的默认启用策略。安装脚本可以应用该策略；管理员也可以使用上面的命令显式启用。仅安装 preset 文件不会立即启用或启动单元。

### 5. 更新、移除和排查

卸载驱动时删除其源配置，刷新会清理对应的监听和产物。需要立即清理时，在删除源配置后执行：

```bash
sudo ll-cdi-drv refresh nvidia
```

普通运行时配置中手工声明的设备引用也需要由维护方同步更新。

通过 systemd 执行的刷新可以这样排查：

```bash
journalctl -u ll-cdi-drv-config.service -u ll-cdi-drv-refresh.service
systemctl status ll-cdi-drv-config.path ll-cdi-drv-refresh.path
systemctl status ll-cdi-drv-watch@nvidia.path
journalctl -u ll-cdi-drv-request@nvidia.service
```

产物缺失时，检查生成器标准输出、必需路径和 DRM 匹配条件。修复错误后重新执行刷新或提交请求，失败请求不会自动重试。手动刷新正常而文件变化未触发刷新时，检查固定入口的状态和动态 `.path` 中的监听路径。

## 规范

源配置字段定义见源码中的 `libs/cdi_drv/schema.json`。本节描述配置含义和运行时选择规则。

### 源配置字段

隐藏文件和配置名不合法的文件不参与配置枚举。每个合法的 `.json` 文件使用独立的配置名；源配置读取普通文件，目录和符号链接会被跳过。

| 字段 | 类型和含义 |
| --- | --- |
| `version` | 必填字符串，值为 `"1"` |
| `generator` | 必填，`command` 或 `linglong` |
| `autoEnable` | 布尔值，默认 `true`，控制是否写入该配置的默认设备引用 |
| `defaultDevice` | 默认启用的最终设备名；内置生成器没有设备配置时，用于命名单个设备。省略时的行为见下文 |
| `watchPathChanged` | 驱动文件、库和生成工具等依赖的绝对路径数组 |
| `argv` | `command` 生成器的程序和参数数组，首项为非空程序名 |
| `timeout` | `command` 生成器的执行超时，单位为秒，整数，默认 `30`；小于等于 `0` 表示不限制执行时间 |
| `kind` | `linglong` 生成器的设备类别，格式为 `<vendor>/<class>` |
| `profile` | `linglong` 生成器的公共资源配置 |
| `deviceProfile` | `linglong` 生成器的设备配置数组，每项包含 `device` 和 `profile` |

### command 的输入输出

`argv` 直接执行程序，不经过 shell。程序名可以是绝对路径，也可以通过可执行程序搜索找到。标准输出提供一份有效的 CDI 规范，类别和设备名取自该规范；标准错误用于诊断信息。

`timeout` 限制单次命令执行及输出读取的总时长，默认 30 秒。例如，`"timeout": 60` 将限制设为 60 秒，`"timeout": 0` 或负数表示不限制执行时间。超时后终止生成器进程组并回收直接子进程，该源配置按生成失败处理，继续处理其他源配置，已领取的请求不会重新入队。此超时与 `refresh-pending --idle-timeout` 的队列空闲等待时间相互独立。

输出可以是 YAML 或 JSON。YAML 读取使用第一份文档。`defaultDevice: "all"` 表示选择名为 `all` 的设备，`all` 的资源范围由生成工具输出决定。

### 内置生成器的资源规则

内置生成器需要 `kind`，以及 `profile` 或非空的 `deviceProfile`。未提供 `profile`，且 `deviceProfile` 缺失或为空时，报告缺少资源配置并跳过该配置。

- 顶层 `profile` 对各设备提供公共资源配置。
- `deviceProfile` 每项生成一个 CDI device，`device` 是最终设备名。
- 未提供设备配置或数组为空时，公共配置生成一个设备，名称取 `defaultDevice`；省略时使用 `<配置名>-linglong`，例如 `vendor-linglong`。设备名必须符合 CDI 设备名规则。
- `deviceNodes`、`mountFiles` 和 `env` 按公共配置在前、设备配置在后的顺序追加。
- 设备级 `drm` 整体替换公共 `drm`；省略时继承公共值。
- 设备配置数组非空时，`defaultDevice` 必须指向数组中声明的设备，不会额外生成一个默认设备；省略时选择第一个实际生成的设备。选中的设备生成失败时，不写入其默认启用引用。

`drm` 使用对象表示匹配规则：

| 字段 | 规则 |
| --- | --- |
| `kernelDriver` | 可省略；提供时按内核驱动名过滤 |
| `pciIds` | 可省略或为空，表示不限制；支持 `1234:5678` 和 `1234:*`，多个条目为候选匹配项 |
| `nodes` | `render`、`primary` 的数组；省略时选择两类，空数组表示跳过 DRM 结点选择 |
| `required` | 可省略，默认 `false`；为 `true` 时，未匹配到 DRM 结点的 profile 会被跳过 |

驱动名与 PCI 条件同时提供时，两者都需要满足。多个匹配结点可以属于同一个 CDI device。`required` 为 `true` 时，未匹配到 DRM 结点的 profile 被跳过，同配置的其它 profile 继续生成；全部被跳过时不产生任何产物。顶层 `profile` 中的选择器由设备配置继承。结点枚举失败时跳过对应设备。

设备路径和挂载路径规则：

| 配置项 | 宿主机路径 | 容器路径 |
| --- | --- | --- |
| `deviceNodes` 对象 | `hostPath`；省略时使用 `path` | `path` |
| `mountFiles` 字符串 | 字符串经过变量替换后的路径 | 与宿主机路径相同 |
| `mountFiles` 对象 | `hostPath` 经过变量替换后的路径 | `path`；省略时与宿主机路径相同 |

挂载使用 `ro,nosuid,nodev,rbind,rprivate`。源路径可以是文件、目录等已存在路径。`required` 默认为 `true`；必需路径缺失时跳过对应设备，`required: false` 时只跳过缺失项。`mountFiles` 字符串项按必需路径处理。

设备没有节点、挂载和环境变量时不生成产物。未匹配到 DRM 结点时，如果其他资源仍然存在，仍可生成设备。最终没有有效设备时，该配置不产生 CDI 和启用产物。

`${LIB_DIR}` 只在 `mountFiles` 的宿主机路径中替换，表示目标系统默认库目录。构建变量 `LINGLONG_CDI_DRV_LIB_DIR` 提供默认值，运行时同名非空环境变量可以覆盖。`$$` 表示字面量 `$`，所以 `$${LIB_DIR}` 得到字面量 `${LIB_DIR}`。

### 文件依赖监听规则

`watchPathChanged` 的条目对应 systemd `PathChanged=`，一个配置的任意依赖变化都提交该配置的刷新请求。目录监听不递归；子目录内的变化需要由相应文件或子目录条目覆盖。语义见 [systemd.path](https://www.freedesktop.org/software/systemd/man/latest/systemd.path.html)。

路径支持 systemd specifier：`%v` 表示运行中的内核版本，`%%` 表示字面量 `%`。路径不支持换行、回车、末尾空格或制表符，以及末尾反斜杠。示例中的监听项用于驱动文件和工具依赖；设备变化由外部事件源或手动刷新处理。

inotify 不能可靠反映 `/sys/module/nvidia/version` 等虚拟文件的内容变化，这类文件不能替代设备或内核模块事件源，见 [inotify(7)](https://man7.org/linux/man-pages/man7/inotify.7.html)。

### 运行时设备选择规则

`devices` 接受字符串和指定规范文件的对象：

```json
{
  "devices": [
    "vendor.example/gpu=render",
    {
      "name": "other.example/gpu=gpu0",
      "spec": "/etc/cdi/other-gpu.yaml"
    }
  ]
}
```

字符串使用 `<kind>=<name>`；对象的 `name` 为完整引用，`spec` 绑定对应规范。普通配置的位置和应用级规则见 [`ll-cli` 运行时配置](../extra/runtime_config.md)。生成的 `cfg` 文件只提供设备选择，其中仅读取 `devices`。

以下规则中的普通配置，是系统、用户、应用和实例配置按加载顺序合并后的结果。各配置文件的 `devices` 列表依次追加；空数组不会清除较早配置中的设备。

设备选择按以下规则进行：

1. 命令行出现 `--device` 时，使用这一组命令行设备；多个 `--device` 互相追加，同一完整设备名只取命令行中第一次出现的引用。
2. 没有命令行设备时，普通配置中非空的 `devices` 与自动启用项合并。普通配置覆盖所有相同完整设备名的自动项，并按合并后的配置列表顺序选择第一次出现的引用；其他完整设备名的自动项继续保留。
3. 合并后的普通配置显式包含 `"devices": []` 时，设备选择为空，也不使用自动启用项。若较早配置已添加设备，后续配置中的空数组不能使合并结果变空。
4. 普通配置没有 `devices` 时，使用生成的自动启用项。没有设备选择时，`ll-cli` 在普通规范目录搜索 `nvidia.com/gpu=all`。显式的空设备列表不会进入这一探测。

字符串设备引用依次搜索当前发布版本的 `spec`、`/etc/linglong/cdi`、`/etc/cdi`、`/var/run/cdi`。`--cdi-spec-dir` 指定普通规范搜索目录及其优先级。同一目录中的规范按文件名排序，选择第一个有效且匹配 `kind` 和 `name` 的规范；新增更高优先级的同名设备可能改变裸引用的选择结果。对象中的 `spec` 和命令行 `--cdi-spec` 直接绑定文件，不参与目录搜索；`--cdi-spec` 对之后出现的 `--device` 生效：

```bash
ll-cli run \
  --cdi-spec /etc/cdi/vendor-a.yaml --device vendor.example/gpu=gpu0 \
  --cdi-spec /etc/cdi/vendor-b.yaml --device vendor.example/gpu=gpu1 \
  org.example.demo
```

相对的 `--cdi-spec-dir` 按调用时的工作目录解释；读取后将规范路径转换为绝对路径再保存到运行上下文，避免恢复上下文时依赖原工作目录。

目录扫描遇到不可读或无效规范时告警并跳过。显式绑定文件读取失败或所选设备不存在时会报错。不同规范的设备编辑按最终设备列表顺序应用。
