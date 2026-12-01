# Luminol lut17 按格调绑定 LUT

为 Panasonic LUMIX DC-S5（MC801，V2.90）上的 Luminol `lut17` 插件增加按照片格调绑定 `.S5L` 的功能。自定 1–4 即使使用相同的基础格调，也能各自绑定不同的 LUT。

- 已绑定的格调使用指定的 LUT，未绑定的格调沿用全局选择和生效范围。
- 绑定按文件名保存。找不到绑定文件时，该格调跳过 LUT。
- 当前补丁将 `0000` 当作无有效格调记录，因此「标准」格调无法单独绑定。切到「标准」后，菜单的绑定操作仍可能指向上一个非零格调。

## 源码补丁

基线为 [LumiMod/Luminol](https://github.com/LumiMod/Luminol) 的 `ee4103af75c2849d574ec81c9589fac62f62afe0`。本仓库收录手册附录 D 的合并补丁，覆盖 `lut17` 插件和对应的 QEMU 回归测试。

把补丁放到该基线的源码根目录后运行以下命令。

```sh
git apply --check lut17-style-binding.patch
git apply lut17-style-binding.patch
```

补丁的 SHA-256 为 `6d88602d20f9fc869203572b2605c1c544b436b339fb7a04420e91a589b33be8`。

发布前已核对补丁与手册校验值一致，确认可在固定基线直接应用，并检查了两个 Python 文件的语法。

## 许可

按 [MIT License](LICENSE) 分发，保留 LumiMod 的版权声明。
