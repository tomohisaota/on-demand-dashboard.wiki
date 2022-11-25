# 現在準備中
Wikiを有効にするために先にPublicにする必要があったため、コードをコミットしていない状態で公開しています。


# はじめに
On Demand Dashboardは、AWS Cloud Watch DashboardをS3に保存し、必要な時だけ有効にするためのCDKスタックです。
Dashboardの無効化、有効化は手動で行うことも、設定に基づき一定期間で自動的に無効化することもできます。

## States

| State        | hasDashboard | hasArchive |  
|--------------|--------------|------------|
| Disabled     | True         | False      |
| Active       | True         | True       |
| Inactive     | False        | True       |
| Deleted(N/A) | N/A          | N/A        |

## Actions
| Action     | From State | To State     | Note        |
|------------|------------|--------------|-------------|
| Enable     | Disabled   | Active       |             |
| Disable    | Active     | Disabled     |             |
| Deactivate | Active     | Inactive     |             |
| Activate   | Inactive   | Active       |             |
| Delete     | Inactive   | Deleted(N/A) | Destructive |