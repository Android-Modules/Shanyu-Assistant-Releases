# 山芋助手 APK 发布

这个私有仓库用于上传和发布已签名的山芋助手 APK。应用的构建和签名在上传前完成。

## 发布新版本

1. 在 Releases 创建草稿，标签填 `vX.Y.Z`。上传已签名的 `Shanyu-Assistant-vX.Y.Z.apk`，保存草稿。
2. 用 `shasum -a 256` 计算 APK 的 SHA-256，也就是用来核对文件的指纹。
3. 打开 Actions → Publish APK → Run workflow，在 `tag` 填版本标签，在 `sha256` 填文件指纹。

Actions 会核对文件指纹、APK 签名、包名和版本。全部通过后，草稿会自动发布到 Releases。

也可以用 GitHub CLI 创建草稿并触发发布。修改下面的标签、文件路径和更新说明即可。

```bash
repo=Android-Modules/Shanyu-Assistant-Releases
tag=v0.1.6
apk="./Shanyu-Assistant-$tag.apk"
checksum=$(shasum -a 256 "$apk" | cut -d ' ' -f 1)

gh release create "$tag" "$apk" --repo "$repo" --draft \
  --title "山芋助手 $tag" --notes '填写本次更新内容'
gh workflow run publish-apk.yml --repo "$repo" --ref main \
  -f tag="$tag" -f sha256="$checksum"
```

对外分发沿用 GPL v3 代码的版本时，请在发布页提供该 APK 对应的源码获取方式。 [GNU GPL v3 第 6 条](https://www.gnu.org/software/gsl/doc/html/gpl.html)
