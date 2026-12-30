# jamcz-tools-archive

这是对 **jamcz.com**（晨钟酱）公开在 123 云盘上的自制工具所做的**非官方归档**。

因 123 云盘免费下载政策收紧，下载需要看广告或付费，故建立本仓库方便大家下载。
如有侵权，请联系本人删除，谢谢。

## 仓库内容

`jamcz.com/` 目录下放置了所有晨钟酱公开在 123 云盘上的自制软件，
与 123 云盘上的文件**完全相同**，未做任何修改，可通过 SHA-256 校验。

- `jamcz.com/` —— 归档的原始文件（未改动）
- `SHA256SUMS.txt` —— 全部文件的 SHA-256 校验值（标准 `sha256sum` 格式）

## 文件清单

| 文件 | 大小 (bytes) | SHA-256 |
| --- | ---: | --- |
| `【免ROOT】MIUI单手模式_V3.0.apk` | 3634642 | `7dc031d322bff5fe2f28f81a4aea712c5fb5d082736be0bc221122bc4c0226b4` |
| `【免ROOT】字体缩放器_V2.1.apk` | 3023319 | `e2d43c9986157aa79c4781d6d00bc263e6bf069f0ca5ac287740b948c2cfc888` |
| `Appbench_v1.0.zip` | 917269 | `c2b4d95f1fbdb11d02a26ffc87ce1b0e8e25e3cdcf18ca8dd8e020883dc8e7ed` |
| `K90U超级风扇1.1.apk` | 18713040 | `cc405f2aa123425a2afff876e647fe23ec7582be276d064074032afb3952badf` |
| `Wakelock_1.0.apk` | 3879812 | `31137c82975cadcaff8984763d44430e0eb7bdbd0873bdb3b7d83c39f2b87e90` |
| `WiFi过滤器1.0.exe` | 87040 | `845215bbae4953118f42139a843a8b5d45be400c182f670128df7b19fce6ed06` |
| `Windows刘海屏V2.1.7z` | 13240 | `e916b9c551ede148f78cbb5d7860e4c56a0ddd3353edeb5daabc60fa9b2a7621` |
| `保密文件夹V1.0.7z` | 12796 | `82b7f2fcfd900bae70ec307077ab68a9a7f407444dcb8d6ffe06cdb7a68c9b19` |
| `纯白通知_1.0.2.apk` | 6483446 | `2e5aaed2591b3310781d3a38fecb63b2e4ebc572dfd4534c8fb371666eb95253` |
| `搞机工具箱_手机版.apk` | 3383186 | `26d8d10949c9cc41a0dce7c7a8fe83e3635cb7517ed24712487b4360cf599421` |
| `搞机工具箱11.1.2.7z` | 3686284 | `c131c57d8d5d2f82856f9d3863dc201a2188a53a120ba7e1ea75035792cc29da` |
| `功率计2.0.0.apk` | 3777734 | `1f4083668444d8120a626d340698e3f331ddce7c2d4cc33abe4e2c89915e2c40` |
| `索尼工具箱.zip` | 6639543 | `fe2aff9b4322d11685e3d71004a999550504d244bfcde3361d2886c5f4bead37` |
| `图种工具.7z` | 29615 | `f37b209968cdcdb7b2f604a0e0c919de8a45f057590bb90ad19e3a26b2c1d7a9` |
| `小米多亲工具箱2.2.0.7z` | 8629086 | `4a28a6325f01c565be95c4a92e74c0c4ee5be4e3d31f3beaf971ac72f3f1441d` |
| `有线上网工具2.0.1.7z` | 2737539 | `b1cecf1c84a470f68e585616f9048e1a7a4501c53c7a4ea02884d1abc829d2ff` |
| `运动警报器.apk` | 3888960 | `51bf17661dda675c25939f99a9adcef922952a235874bdffb15bfe46dd81c316` |
| `子系统助手_V1.0.zip` | 2851835 | `99db9666b6c0fd6d99c26bf1cda96ae055aec03819ae3a56662d1815c5c4e4da` |
| `字体小助手.7z` | 16789466 | `39f005b56ef48a84e3601ff0a43e9983b2c08bc405704a92b43884bdcdd8ab4a` |

> 共 19 个文件。清单以仓库内 `SHA256SUMS.txt` 为准，本表仅供快速查阅。

## 校验方法

### 自动校验（推荐）

在仓库根目录执行：

```bash
sha256sum -c SHA256SUMS.txt
```

Windows PowerShell：

```powershell
cd jamcz.com
Get-Content ..\SHA256SUMS.txt | ForEach-Object {
    $hash, $name = $_ -split '  ', 2
    if ((Get-FileHash -LiteralPath $name -Algorithm SHA256).Hash -eq $hash.ToUpper()) {
        "OK   $name"
    } else {
        "FAIL $name"
    }
}
```

### 手动校验单个文件

```bash
sha256sum "jamcz.com/文件名"
```

Windows PowerShell：

```powershell
Get-FileHash -LiteralPath "jamcz.com\文件名" -Algorithm SHA256
```

比对得到的 64 位十六进制字符串是否与上表 / `SHA256SUMS.txt` 一致。
一致即说明下载到的文件与 123 云盘原文件完全相同、未被修改。

## 免责声明

本仓库仅为个人备份与分享用途，不提供任何修改版或破解版。
所有文件版权归原作者 **晨钟酱** 所有。如原作者认为不妥，请联系删除。
