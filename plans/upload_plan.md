# GitHub 上传优化计划 (WordPress)

为了将 500MB 的项目缩减到 100MB 以内并保持“干净”的代码库，我们将通过 `.gitignore` 排除所有非必要的二进制文件、备份和核心文件。

## 1. 排除策略 (已选：保留 WordPress 核心文件)

### A. 必须排除的 (主要占用空间)
- **上传目录**: `wp-content/uploads/` (图片、视频等)
- **备份与暂存**:
  - `wp-content/wpvividbackups/`
  - `wp-content/wpvivid_staging/`
  - `wp-content/wpvivid_uploads/`
  - `wp-content/upgrade/`
  - `wp-content/upgrade-temp-backup/`
- **缓存目录**:
  - `wp-content/cache/`
  - `wp-content/litespeed/`
  - `wp-content/mmd-cache/`

### B. 安全与清理
- **配置文件**: `wp-config.php` (包含敏感数据库信息)
- **服务器配置**: `.htaccess` (通常根据服务器环境变化)
- **日志文件**: `*.log`, `error_log`

### C. 保留的内容 (总计约 60-90MB)
- **WP 核心**: `wp-admin/`, `wp-includes/`, 以及根目录下的核心 PHP 文件。
- **扩展内容**: `wp-content/themes/`, `wp-content/plugins/`。

## 2. 实施方案
我们将创建一个 `.gitignore` 文件，该文件将确保上述目录被排除在 Git 追踪之外。

```mermaid
graph TD
    Root[项目根目录 500MB+] --> Keep[保留 - 代码]
    Root --> Ignore[排除 - 冗余数据]
    
    Keep --> Themes[wp-content/themes]
    Keep --> Plugins[wp-content/plugins]
    
    Ignore --> Uploads[wp-content/uploads - 图片]
    Ignore --> Backups[wpvividbackups - 备份]
    Ignore --> Core[wp-admin/wp-includes - 核心文件]
    Ignore --> Config[wp-config.php - 敏感信息]
```
