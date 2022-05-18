1. Otevřít projekt. 


2. Vpravo v záložce Maven klikněte na Stáhnout zdroje a dokumentaci a stáhněte si zdrojový kód a dokumentaci použitých frameworků.

![image](https://user-images.githubusercontent.com/87754681/169140966-3ce1a9f9-3d8a-489d-af87-1317aa1afcc1.png)

3. Nainstalujte server MySQL. 
- Login a heslo **root**. 
- Port **3306**.

Přihlaste se a spusťte skript init.sql, který najdete v kořenovém adresáři projektu.


4. Konfigurace spouštění aplikací přes Tomcat:

   4.1. Vyberte Edit Configurations... v možnostech spuštění:

   ![image](https://user-images.githubusercontent.com/87754681/169141042-1dd322be-8237-4eb7-abba-412be9ecc4b2.png)

   4.2. Kliknutím na „plus“ otevřete seznam možných konfigurací.

   4.3. Z rozevírací nabídky vyberte možnost Local.

   ![image](https://user-images.githubusercontent.com/87754681/169141182-d55a42c2-4024-46e5-90e7-b2595571c4f0.png)

   4.4. Na kartě Server nakonfigurujte vše, jak je znázorněno na snímku obrazovky (kromě verze Tomcat – 
   použijte nejnovější):

  ![image](https://user-images.githubusercontent.com/87754681/169141283-7f070939-15ab-4013-a02c-f75ec83b31d2.png)

   4.5. Na kartě Deployment klikněte na „plus“ a přidejte artefakt „sp_ts1: war exploded“, jak je 
   znázorněno na snímku obrazovky.

  ![image](https://user-images.githubusercontent.com/87754681/169141356-5a9b050c-e4b5-4cb7-b20b-278a594a40d8.png)

   4.6. Spusťte aplikaci. V prohlížeči se otevře úvodní stránka.