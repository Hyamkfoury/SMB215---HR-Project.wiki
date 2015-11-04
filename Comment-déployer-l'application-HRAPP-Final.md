
   Comment déployer l'application HRAPP Final?

Aller à MySQL en ligne de commande et exécutez: source c: \ hrdb.sql ceci cré la base de données, 
les tables, les contraintes, les procédures stockées, les "Views" et les données d'insertion dans des tables.
Copiez mysql-connecto-java-5.1.37-bin.jar à c:\glassfish3\glassfish\domains\domain1\lib
Aller à l'outil d'administration GlassFish et déployer le HRAPP.WAR
Fonctionner l'application HRAPP en tapant localhost:8080/HRAPP//login.jsp
Nom d'utilisateur: 100 et mot de passe: password
