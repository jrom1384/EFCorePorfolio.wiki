![](https://lh3.googleusercontent.com/tiOhG55wst6kNfiQTKi5Q0NtFtapJD1VwrOvkmZoS4YvQckrDBKFSZ6GhRobqTZDCbFuNVjSAYdIS2LzApVnl9n7FbTtTD1Se0cjdFy9WyUb5J7oObNrM6vIxJrWwPrYRK_7BpQ8g9tcC-WKt5qdZnUwpjCmcL2m9uLcJ9sofmWcgRw4p0YZX50bOdniKBqEoL0VWzl0Tu2Bg_8uy5qvzKfkBIiHHNXM3Lo9k9qEfV_OF09-AbdPCU_LwWFRaKtn_iXcF7VKE454031LK85eG99Nty04iQrWLaQ4Kc14Jxu7x6QTKXe4vb1FPYxKPjMXo1Y27hyoZL0DbOvZWCG_8ZFYnV_d1qNgQ_HiVpaqhYzOPkcap298BU0eo8MqwJhIQ_lZW12OBHlkjASQq73-KsAvtRirfozrESrQR2XdWNpIZdbQuu8Q36xp-OTX069cdB6XnFR27WCT1TKIh5S7pXLNbr1k0hHI2a79_DG7qLOyfs38DuymMGC9hKSJRB1zxlqS38gFs4QW1IvghHwL3XoErZzvwHwoJbrQMHDvv8xh74gSVEvVqmbFHxNzexiXCH0uolyYGpLphG72bdx5r8_D94nMnvBT5W7qghSTcN-qyY1ctBcVn6bACFJC2lTSA34DU75JxA0TxDOG75mv22eW2HViaJX8f8rTFaYRqTy3uL1c0Q_qyCfjhJ_EZto6MXf16HYvX5Ysmp65O-gBUm3vlz_wCrxr0ZyIW0pmZja3iIcX=w1009-h771-no)

**EFCore.Common**
- Contains classes used for all projects.

**EFCore.DataLayer**
- Manages SQL Database CRUD operations, contains Entity Framework Classes and Seeder objects. Follows repository pattern in accessing database objects.

**EFCore.ServiceLayer**
- The Business logic layer and the service classes. This contains most of the data validation.

**EFCore.API**
- Web Service with JWT authentication and Swagger UI. Exposed service to exchange data over the internet/network.

**EFCore.DTO**
- Data Transfer Objects, data containers for moving data between Service Layers and Presentation Layers.

**EFCore.MVC**
- Asp.Net Core 2.2, MVC Web, Email Registration and facebook login. Contains listing for departments, employees, projects, roles and assignments.

**EFCore.Razor**
- Asp.Net Core 2.2, Similar to EFCore.MVC but in Razor Page format. Also contains listing for departments, employees, projects, roles and assignments.

**EFCore.Utilities**
- Helper classes such as Email Sender, String Trimming, Serilog, Hashers and etc.