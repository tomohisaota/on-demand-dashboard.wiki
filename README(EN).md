# Getting Started
On Demand Dashboard is CDK stack which help you to archive CloudWatch Dashboards to S3, on restore them when you needed.

You can deactivate dashboards manually, or you can configure the stack to deactivate dashboards after TTL.

![state](https://user-images.githubusercontent.com/1073604/204402845-7d8ae336-2f7e-4d1b-8f1f-621e1ba93e66.png)

# Building Blocks
![buildingblocks drawio](https://user-images.githubusercontent.com/1073604/204416581-cda1263d-1366-4a04-88d7-001406c79c73.png)

# Demo Rule

「OnDemandDashboardAdmin」「Dummy1」is manually configured、and automatically deactivated after 3min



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


<img width="864" alt="screenshot1" src="https://user-images.githubusercontent.com/1073604/204417644-7a1ac2ae-5141-42a7-b401-ea469592eddb.png">
<img width="863" alt="screenshot2" src="https://user-images.githubusercontent.com/1073604/204417649-b1439181-bb2e-4fb3-9d23-690d82b370f2.png">
<img width="862" alt="screenshot3" src="https://user-images.githubusercontent.com/1073604/204417651-a49b803e-fd5c-4d77-8764-7a4cb1df3fd5.png">
