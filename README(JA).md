# はじめに
On Demand Dashboardは、AWS Cloud Watch DashboardをS3に保存し、必要な時だけ有効にするためのCDKスタックです。
Dashboardの無効化、有効化は手動で行うことも、設定に基づき一定期間で自動的に無効化することもできます。

![state](https://user-images.githubusercontent.com/1073604/204402845-7d8ae336-2f7e-4d1b-8f1f-621e1ba93e66.png)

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

# 構成

![buildingblocks drawio](https://user-images.githubusercontent.com/1073604/204170269-c4464027-cba2-4b25-b20f-6caec1518762.png)

# Demo Rule

「OnDemandDashboardAdmin」「Dummy1」を手動で管理可能に設定し、最後にActivateしてから３分経過したらDeactivateする


    Demo1: [
        {
            ruleName: "Manual",
            archive: "Manual",
            matchByName: [
                "OnDemandDashboardAdmin",
                "Dummy1",
            ],
            allowActivate: true,
            allowDeactivate: true,
            allowDelete: true,
            ttl: Duration.minutes(3).toMilliseconds()
        },
    ],


<img width="825" alt="on-demand-dashboard" src="https://user-images.githubusercontent.com/1073604/204016701-117cde7f-51f1-4c89-b552-324b42c27ecf.png">