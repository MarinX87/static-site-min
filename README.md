# 最小可部署静态站点

这是一个可以直接用于 S3 + CloudFront 的最小示例，并配套 `buildspec.yml` 以供 CodeBuild/CodePipeline 使用。

## 快速开始（摘要）
1. 在 AWS 上创建 **私有 S3 桶** 与 **CloudFront 分配（OAC）**，记录分配 ID。
2. 在 **CodePipeline** 里接入 GitHub，本项目作为 Source；Build 阶段选择 CodeBuild。
3. 在 **CodeBuild** 的环境变量里设置：
   - `S3_BUCKET` = 你的站点桶名
   - `CF_DIST_ID` = 你的 CloudFront 分配 ID
   - （可选）`AWS_REGION` = 区域，默认 ap-northeast-1
4. 首次 push 后，页面会自动部署到 S3，并触发 CloudFront 失效。

## 目录结构
```
src/            # 站点内容
  index.html
  styles.css
  app.js
buildspec.yml   # 部署脚本（s3 sync + cloudfront invalidation）
```

## 自定义
- 将页面内容替换为你的实际站点；
- 如果使用前端构建工具（Vite/Next 等），把构建输出目录（如 dist/）作为 artifacts base-directory；
- 对静态资源使用长缓存，对 HTML 使用短缓存，避免刷新不及时问题。
