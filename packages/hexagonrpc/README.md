<!-- SPDX-License-Identifier: MIT -->

# hexagonrpc

Upstream [linux-msm/hexagonrpc](https://github.com/linux-msm/hexagonrpc) packaged for `aarch64`. Provides `libhexagonrpc`, `hexagonrpcd` (`hexagonrpcd-sdsp.service`, `hexagonrpcd-adsp-sensorspd.service`, `hexagonrpcd-adsp-rootpd.service`), the `fastrpc` system user (`sysusers.d`), and udev permissions (`0660`, group `fastrpc`) on `/dev/fastrpc-*`.

Device-specific served files (sensor JSON configs, persist registry, and `socinfo` links) belong on the phone under `/usr/share/qcom/<soc>/<vendor>/<device>/` rather than in git, paired with a device systemd drop-in passing `-R <root>`.

One package serves every phone that runs it: the Samsung Galaxy S20 FE ([#1215](https://github.com/derekross/omamobile/pull/1215)), the OnePlus 7T Pro ([#931](https://github.com/derekross/omamobile/pull/931)) and the OnePlus 8T ([#1138](https://github.com/derekross/omamobile/pull/1138)). It is built only when named (`tools/build-packages`).

## Source and patches

Upstream's git at `da7a374` (v0.5.0 plus 20 commits: upstream's interp4 conversion and handle API), pinned by commit and by the sha256 makepkg takes of its `git archive`. The patches apply in order with `patch -F0`:

| Patch | What | For |
| --- | --- | --- |
| 0001 | the listener keeps serving after a call it does not implement, instead of quitting | OnePlus 13 (apps_std method 36 on the SM8750 ADSP) |
| 0002 | `/sys/project_info` from `<root>/project_info/` | OnePlus 7T Pro (its SLPI firmware reads the project name) |
| 0003 | `sns_reg_version` and `parsed_file_list.csv` beside the registry, from `<root>/sensors/`, empty when missing | OnePlus 8T, S20 FE, 7T Pro (without them the sensors PD rebuilds the registry and registers no sensor) |
| 0004 | `/sys/class/sensors/ssc_core/ssc_hw_rev` from `<root>/socinfo/ssc_hw_rev`, empty when missing | S20 FE |

`test/all` checks the pins, that these four are the only patches and are applied in this order with no fuzz, and what each one maps.
