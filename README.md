# Engineering Lab Notes

个人工程实验记录。记录观察值、假设和待验证问题，避免将单次实测误认为设备的通用规格。

- [Nintendo Switch 5 GHz 热点信道兼容性实验](switch-5ghz-hotspot.md)

本仓库草稿仅含技术笔记，不含第三方软件或个人网络信息。

## 补充实验记录

- [DroidDeck / DXVK 兼容性实验](droiddeck-dxvk-compatibility.md)
- [Nikon Zfc RAW 传输性能实验](nikon-zfc-transfer-benchmark.md)

## 实验方法 / Experimental method

本仓库以观察、假设、复测为基本记录结构，不将个体设备的结果直接推断为通用规律。

| 实验 | 技术原理与复测重点 |
|---|---|
| Nikon Zfc | 吞吐量等于实际传输字节数除以耗时；无线和 USB 的链路、协议及应用处理开销不同，需固定文件与计时边界。 |
| Nintendo Switch | 热点设置与终端显示的信道可能采用不同口径；通过独立测量区分主信道、中心频率与扫描结果，按地区法规选择信道。 |
| DroidDeck / DXVK | DXVK 将 Direct3D 调用映射至 Vulkan（具体路径依版本与兼容层配置）；组件变化可能改变兼容性，但单次成功不足以判定崩溃根因。 |

建议新笔记包含日期、设备与版本、变量、测量方法、原始观察、局限以及复测计划。以上为实验原理和建议，不新增未经测量的结果。

## 许可与免责声明 / License and disclaimer

- [第三方许可 / Third-party notices](THIRD_PARTY_NOTICES.md)
- [免责声明 / Disclaimer](DISCLAIMER.md)
- [项目许可证 / License](LICENSE)

本仓库记录个人设备的观察及历史实验，不是厂商规格、兼容性认证或性能保证。未经复测不得把单次结果推广到所有设备、地区及版本。无线实验应遵守当地无线电规则；使用第三方工具及游戏素材应遵守相应许可和服务条款。公开反馈前移除账户、网络标识、设备序列号和私人日志。
