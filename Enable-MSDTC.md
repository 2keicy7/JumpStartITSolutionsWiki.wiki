### ✔ Enable MSDTC
- Click **Start Menu.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/01.%20Click%20Start%20Menu.png)

- Enter **Component Services.**
- Click **Run as Administrator.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/02.%20Search%20Component%20Services.png)

- Right click **Local DTC.**
- Click **Properties.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/03.%20Right%20Click%20Local%20DTC.png)

- Go to **Security** tab.
- ✅ Check Network DTC Access.
- ✅ Check Allow Remote Clients.
- ✅ Check Allow Remote Administration.
- ✅ Check Allow Inbound.
- ✅ Check Allow Outbound.
- 🔘 Select No Authentication Required.
- ✅ Check Enable XA Transactions.
- ✅ Check Enable SNA LU 6.2 Transactions.
- Click **OK** button.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/04.%20Security%20Tab.png)

- Click **Start Menu.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/01.%20Click%20Start%20Menu.png)

- Enter **cmd.**
- Click **Run as Administrator.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/05.%20CMD.png)

- Enter **msdtc -uninstall.**
- Press Enter.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/06.%20MSDTC%20-uninstall.png)

- Enter **msdtc -install.**
- Press Enter.

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/07.%20MSDTC%20-install.png)

- Close cmd window.

- Click **Start Menu.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/01.%20Click%20Start%20Menu.png)

- Enter **services.**
- Click **Run as Administrator.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/08.%20Services.png)

- Right-click **Distributed Transaction Coordinator** and click **Properties** (or double-click it to open the properties directly).

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/09.%20DTC.png)

- Change **Startup type** to **Automatic.**
- Click **Start** button.
- Click **OK.**

![](https://github.com/2keicy7/JumpStartITSolutionsWiki/blob/main/Troubleshooting%20guide/MSDTC/10.%20Start%20DTC.png)

- 💻 Restart the **computer.**

## Next Step
* 📖 Read more about the [**Accounting System**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Accounting-System-User-Guide)
* 📖 Read more about the [**POS System**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Point-of-Sale-System-User-Guide)
* 📖 Read more about the [**POS Client**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/POS-Client)
* 📖 Read more about the [**Troubleshooting Guide**](https://github.com/2keicy7/JumpStartITSolutionsWiki/wiki/Troubleshooting-Guide)