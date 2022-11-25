# 現在準備中
Wikiを有効にするために先にPublicにする必要があったため、コードをコミットしていない状態で公開しています。


# はじめに
On Demand Dashboardは、AWS Cloud Watch DashboardをS3に保存し、必要な時だけ有効にするためのCDKスタックです。
Dashboardの無効化、有効化は手動で行うことも、設定に基づき一定期間で自動的に無効化することもできます。


# Demo Rule
    Demo: [
        {
            ruleName: "Protect ODD",
            catchOnDemandDashboard: true,
            archive: "Disabled",
        },
        {
            ruleName: "Demo",
            catchDashboardByName: ["OnDemandDashboardDebug"],
            archive: "Manual",
            allowActivate: true,
            allowDeactivate: true,
            allowDelete: true,
            ttl: Duration.days(3).toMilliseconds()
        },
    ],


<img width="825" alt="on-demand-dashboard" src="https://user-images.githubusercontent.com/1073604/204016701-117cde7f-51f1-4c89-b552-324b42c27ecf.png">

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