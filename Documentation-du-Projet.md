Sommaire
Chapitre 1: Création des tables et des relations	3
Chapitre 2 : Diagramme Entité - Relations	11
Chapitre 3 : Connexion à la base de données Oracle	12
3.1. Configuration de l’application dans JDeveloper	12
3.1.1 Création d'une application et d’un projet	12
3.2 Connexion à la base de données Oracle à partir d'une application Java	12
3.2.1 Création d'une classe Java dans JDeveloper	12
3.2.2 Ajout des bibliothèques  JDBC et JSP	14
3.2.3 Import packages JDBC dans une application Java	15
3.2.4 Déclaration des variables de connexion	15
3.2.5 Création de la méthode de connexion	16
Chapitre 4 : Affichage des données	17
4.1. Créer une méthode dans JDeveloper pour afficher les données	17
4.2 Créer les pages JSP	18
4.2.1 Créer une simple page JSP	18
4.2.2 Ajouter “Static Content” à la Page JSP:	18
4.2.3 Ajouter un Style à la Page JSP	19
4.3 Ajouter un contenu dynamique à  la page JSP: Résultats de la requête de base de données	20
4.3.1 Ajouter un JSP useBean Tag pour initialiser la classe DataHandler	20
4.3.2 Créer Result Set	21
4.3.3 Ajouter une Table à la Page JSP pour afficher Result Set	22
4.4 Filtrage de la requête Result Set	24
4.4.1 Créer une Méthode Java pour filtrer les résultats:	24
4.4.2 Ajouter la commande “Filter”à la page JSP	25
4.4.3 Afficher les informations filtrées JSP Page	26
Chapitre 5: Mise à jour des Données	28
5.1 Créer un JavaBean	28
5.1.1Créer un JavaBean dans JDeveloper	28
5.1.2 Définir les propriétés et les méthodes de JavaBean	28
5.2 Mise à jour des données  de la  classe Java	31
5.2.1 Créer une Méthode pour identifier le dossier de l’employé	31
5.2.2 Créer une méthode pour mettre à jour les données des employés	33
5.2.3 Ajouter un lien pour accéder à une page de mise à jour	37
5.2.4 Créer la Page JSP pour modifier les données des employés	39
5.2.5 Création d'une page JSP pour une action de mise à jour	41



 
Chapitre 1: Création des tables et des relations 

 
CREATE TABLE HR.COUNTRIES 
(
  COUNTRY_ID CHAR(2 BYTE) NOT NULL 
, COUNTRY_NAME VARCHAR2(40 BYTE) 
, REGION_ID NUMBER 
, CONSTRAINT COUNTRY_C_ID_PK PRIMARY KEY 
  (
    COUNTRY_ID 
  )
  ENABLE 
) 

CREATE TABLE HR.DEPARTMENTS 
(
  DEPARTMENT_ID NUMBER(4, 0) NOT NULL 
, DEPARTMENT_NAME VARCHAR2(30 BYTE) NOT NULL 
, MANAGER_ID NUMBER(6, 0) 
, LOCATION_ID NUMBER(4, 0) 
);

CREATE TABLE HR.EMPLOYEES 
(
  EMPLOYEE_ID NUMBER(6, 0) NOT NULL 
, FIRST_NAME VARCHAR2(20 BYTE) 
, LAST_NAME VARCHAR2(25 BYTE) NOT NULL 
, EMAIL VARCHAR2(25 BYTE) NOT NULL 
, PHONE_NUMBER VARCHAR2(20 BYTE) 
, HIRE_DATE DATE NOT NULL 
, JOB_ID VARCHAR2(10 BYTE) NOT NULL 
, SALARY NUMBER(8, 2) 
, COMMISSION_PCT NUMBER(2, 2) 
, MANAGER_ID NUMBER(6, 0) 
, DEPARTMENT_ID NUMBER(4, 0) 
);

CREATE TABLE HR.JOBS 
(
  JOB_ID VARCHAR2(10 BYTE) NOT NULL 
, JOB_TITLE VARCHAR2(35 BYTE) NOT NULL 
, MIN_SALARY NUMBER(6, 0) 
, MAX_SALARY NUMBER(6, 0) 
);

CREATE TABLE HR.JOB_HISTORY 
(
  EMPLOYEE_ID NUMBER(6, 0) NOT NULL 
, START_DATE DATE NOT NULL 
, END_DATE DATE NOT NULL 
, JOB_ID VARCHAR2(10 BYTE) NOT NULL 
, DEPARTMENT_ID NUMBER(4, 0) 
);

CREATE TABLE HR.LOCATIONS 
(
  LOCATION_ID NUMBER(4, 0) NOT NULL 
, STREET_ADDRESS VARCHAR2(40 BYTE) 
, POSTAL_CODE VARCHAR2(12 BYTE) 
, CITY VARCHAR2(30 BYTE) NOT NULL 
, STATE_PROVINCE VARCHAR2(25 BYTE) 
, COUNTRY_ID CHAR(2 BYTE) 
);

CREATE TABLE HR.REGIONS 
(
  REGION_ID NUMBER NOT NULL 
, REGION_NAME VARCHAR2(25 BYTE) 
); 
CREATE TABLE "HR"."REQUESTS" 
   (	"FROMDATE" NVARCHAR2(50), 
	"TODATE" NVARCHAR2(50), 
	"NOTE" VARCHAR2(400 BYTE), 
	"STATUS" VARCHAR2(100 BYTE), 
	"TYPE" VARCHAR2(20 BYTE), 
	"EMPID" NUMBER(*,0), 
	"REQ_ID" NUMBER(10,0), 
	 CONSTRAINT "PRIMKEY" PRIMARY KEY ("REQ_ID"));

CREATE UNIQUE INDEX HR.DEPT_ID_PK ON HR.DEPARTMENTS (DEPARTMENT_ID ASC);

CREATE INDEX HR.DEPT_LOCATION_IX ON HR.DEPARTMENTS (LOCATION_ID ASC);

CREATE INDEX HR.EMP_DEPARTMENT_IX ON HR.EMPLOYEES (DEPARTMENT_ID ASC);

CREATE UNIQUE INDEX HR.EMP_EMP_ID_PK ON HR.EMPLOYEES (EMPLOYEE_ID ASC);

CREATE INDEX HR.EMP_JOB_IX ON HR.EMPLOYEES (JOB_ID ASC);

CREATE INDEX HR.EMP_MANAGER_IX ON HR.EMPLOYEES (MANAGER_ID ASC);

CREATE INDEX HR.EMP_NAME_IX ON HR.EMPLOYEES (LAST_NAME ASC, FIRST_NAME ASC);

CREATE UNIQUE INDEX HR.JOB_ID_PK ON HR.JOBS (JOB_ID ASC);

CREATE INDEX HR.JHIST_DEPARTMENT_IX ON HR.JOB_HISTORY (DEPARTMENT_ID ASC);

CREATE INDEX HR.JHIST_EMPLOYEE_IX ON HR.JOB_HISTORY (EMPLOYEE_ID ASC);

CREATE UNIQUE INDEX HR.JHIST_EMP_ID_ST_DATE_PK ON HR.JOB_HISTORY (EMPLOYEE_ID ASC, START_DATE ASC);

CREATE INDEX HR.JHIST_JOB_IX ON HR.JOB_HISTORY (JOB_ID ASC);

CREATE INDEX HR.LOC_CITY_IX ON HR.LOCATIONS (CITY ASC);

CREATE INDEX HR.LOC_COUNTRY_IX ON HR.LOCATIONS (COUNTRY_ID ASC);

CREATE UNIQUE INDEX HR.LOC_ID_PK ON HR.LOCATIONS (LOCATION_ID ASC);

CREATE INDEX HR.LOC_STATE_PROVINCE_IX ON HR.LOCATIONS (STATE_PROVINCE ASC);

CREATE UNIQUE INDEX HR.REG_ID_PK ON HR.REGIONS (REGION_ID ASC);

ALTER TABLE HR.DEPARTMENTS
ADD CONSTRAINT DEPT_ID_PK PRIMARY KEY 
(
  DEPARTMENT_ID 
)
USING INDEX DEPT_ID_PK
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_EMP_ID_PK PRIMARY KEY 
(
  EMPLOYEE_ID 
)
USING INDEX EMP_EMP_ID_PK
ENABLE;

ALTER TABLE HR.JOBS
ADD CONSTRAINT JOB_ID_PK PRIMARY KEY 
(
  JOB_ID 
)
USING INDEX JOB_ID_PK
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_EMP_ID_ST_DATE_PK PRIMARY KEY 
(
  EMPLOYEE_ID 
, START_DATE 
)
USING INDEX JHIST_EMP_ID_ST_DATE_PK
ENABLE;

ALTER TABLE HR.LOCATIONS
ADD CONSTRAINT LOC_ID_PK PRIMARY KEY 
(
  LOCATION_ID 
)
USING INDEX LOC_ID_PK
ENABLE;

ALTER TABLE HR.REGIONS
ADD CONSTRAINT REG_ID_PK PRIMARY KEY 
(
  REGION_ID 
)
USING INDEX REG_ID_PK
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_EMAIL_UK UNIQUE 
(
  EMAIL 
)
ENABLE;

ALTER TABLE HR.COUNTRIES
ADD CONSTRAINT COUNTR_REG_FK FOREIGN KEY
(
  REGION_ID 
)
REFERENCES HR.REGIONS
(
  REGION_ID 
)
ENABLE;

ALTER TABLE HR.DEPARTMENTS
ADD CONSTRAINT DEPT_LOC_FK FOREIGN KEY
(
  LOCATION_ID 
)
REFERENCES HR.LOCATIONS
(
  LOCATION_ID 
)
ENABLE;

ALTER TABLE HR.DEPARTMENTS
ADD CONSTRAINT DEPT_MGR_FK FOREIGN KEY
(
  MANAGER_ID 
)
REFERENCES HR.EMPLOYEES
(
  EMPLOYEE_ID 
)
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_DEPT_FK FOREIGN KEY
(
  DEPARTMENT_ID 
)
REFERENCES HR.DEPARTMENTS
(
  DEPARTMENT_ID 
)
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_JOB_FK FOREIGN KEY
(
  JOB_ID 
)
REFERENCES HR.JOBS
(
  JOB_ID 
)
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_MANAGER_FK FOREIGN KEY
(
  MANAGER_ID 
)
REFERENCES HR.EMPLOYEES
(
  EMPLOYEE_ID 
)
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_DEPT_FK FOREIGN KEY
(
  DEPARTMENT_ID 
)
REFERENCES HR.DEPARTMENTS
(
  DEPARTMENT_ID 
)
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_EMP_FK FOREIGN KEY
(
  EMPLOYEE_ID 
)
REFERENCES HR.EMPLOYEES
(
  EMPLOYEE_ID 
)
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_JOB_FK FOREIGN KEY
(
  JOB_ID 
)
REFERENCES HR.JOBS
(
  JOB_ID 
)
ENABLE;

ALTER TABLE HR.LOCATIONS
ADD CONSTRAINT LOC_C_ID_FK FOREIGN KEY
(
  COUNTRY_ID 
)
REFERENCES HR.COUNTRIES
(
  COUNTRY_ID 
)
ENABLE;

ALTER TABLE HR.REQUESTS
ADD CONSTRAINT REQ_EMP_ID _FK FOREIGN KEY
(
  EMPID 
)
REFERENCES HR.EMPLOYEES
(
  EMPLOYEE_ID 
)
ENABLE

ALTER TABLE HR.COUNTRIES
ADD CONSTRAINT COUNTRY_ID_NN CHECK 
("COUNTRY_ID" IS NOT NULL)
ENABLE;

ALTER TABLE HR.DEPARTMENTS
ADD CONSTRAINT DEPT_NAME_NN CHECK 
("DEPARTMENT_NAME" IS NOT NULL)
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_EMAIL_NN CHECK 
("EMAIL" IS NOT NULL)
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_HIRE_DATE_NN CHECK 
("HIRE_DATE" IS NOT NULL)
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_JOB_NN CHECK 
("JOB_ID" IS NOT NULL)
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_LAST_NAME_NN CHECK 
("LAST_NAME" IS NOT NULL)
ENABLE;

ALTER TABLE HR.EMPLOYEES
ADD CONSTRAINT EMP_SALARY_MIN CHECK 
(salary> 0)
ENABLE;

ALTER TABLE HR.JOBS
ADD CONSTRAINT JOB_TITLE_NN CHECK 
("JOB_TITLE" IS NOT NULL)
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_DATE_INTERVAL CHECK 
(end_date>start_date)
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_EMPLOYEE_NN CHECK 
("EMPLOYEE_ID" IS NOT NULL)
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_END_DATE_NN CHECK 
("END_DATE" IS NOT NULL)
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_JOB_NN CHECK 
("JOB_ID" IS NOT NULL)
ENABLE;

ALTER TABLE HR.JOB_HISTORY
ADD CONSTRAINT JHIST_START_DATE_NN CHECK 
("START_DATE" IS NOT NULL)
ENABLE;

ALTER TABLE HR.LOCATIONS
ADD CONSTRAINT LOC_CITY_NN CHECK 
("CITY" IS NOT NULL)
ENABLE;

ALTER TABLE HR.REGIONS
ADD CONSTRAINT REGION_ID_NN CHECK 
("REGION_ID" IS NOT NULL)
ENABLE;

COMMENT ON TABLE HR.COUNTRIES IS 'country table. References with locations table';

COMMENT ON TABLE HR.DEPARTMENTS IS 'Departments table that shows details of departments where employees work. References with locations, employees, and job_history tables';

COMMENT ON TABLE HR.EMPLOYEES IS 'employees table. References with departments,
jobs, job_history tables. Contains a self reference.';

COMMENT ON TABLE HR.JOBS IS 'jobs table with job titles and salary ranges. 
References with employees and job_history table.';

COMMENT ON TABLE HR.JOB_HISTORY IS 'Table that stores job history of the employees. If an employee changes departments within the job or changes jobs within the department,

New rows get inserted into this table with old job information of the employee contains a complex primary key: employee_id + start_date. References with jobs, employees, and departments tables.';

COMMENT ON TABLE HR.LOCATIONS IS 'Locations table that contains specific address of a specific office, warehouse, and/or production site of a company. Does not store addresses / locations of customers. References with the departments and countries tables. ';

 
Chapitre 2 : Diagramme Entité - Relations

 
 
Chapitre 3 : Connexion à la base de données Oracle 
3.1. Configuration de l’application dans JDeveloper

3.1.1 Création d'une application et d’un projet 
Tout d’abord, créez  une application commençant par la création d’un projet comme suit: 
1. Dans le navigateur de l'application, cliquez sur « New » application. 
2. « Create Generic Application » wizard est activé. Entrez le nom de l’application « HRApp » dans le champ « Nom de l'application », et de la liste des applications, sélectionnez l’Application générique. Cliquez sur Suivant. 
3. Entrez le nom du projet. Cliquez sur Terminer. 
4 La nouvelle application « HRApp » est affichée dans le navigateur application. Configurez le projet et l'application dans JDeveloper
5 Enregistrez votre application, dans le menu Fichier, sélectionnez Enregistrer tout. 

3.2 Connexion à la base de données Oracle à partir d'une application Java 

3.2.1 Création d'une classe Java dans JDeveloper
Créer une classe Java appelée DataHandler, qui contiendra les méthodes pour récupérer la base de données et modifier les données. 
1. Dans le Navigateur application, faire right-click et sélectionnez « New ». 
2. Dans « New Gallery», sélectionnez la catégorie « General ». Dans la liste des éléments, sélectionnez une classe Java, puis cliquez sur OK. 
3. Dans « Create Java Class »,  faire entrez le nom de la classe « DataHandler » et le package « hr ».
 
 
La classe « DataHandler » est créé et affichée dans l'éditeur Java Source. La déclaration de package, la déclaration de classe et le constructeur sont créé par défaut.
  





3.2.2 Ajout des bibliothèques  JDBC et JSP 
Pour inclure les bibliothèques dans le projet, suivez les étapes suivants: 
1. Double-cliquez sur « View » projet dans le Navigateur application pour afficher les Propriétés du projet. 
2. Cliquez sur « Bibliothèques et Classpath », puis cliquez sur « Add Library ». 
 
 


3. Sélectionnez  « JSP Runtime » et cliquez sur OK pour l'ajouter à la liste des bibliothèques. De même, ajouter la bibliothèque JDBC Oracle. 
4 Cliquez sur OK. 

3.2.3 Import packages JDBC dans une application Java 
Pour utiliser JDBC dans l'application Java, import les packages JDBC comme ci-dessous: 
packagehr;
importjava.sql.Connection;
importoracle.jdbc.pool.OracleDataSource;
3.2.4 Déclaration des variables de connexion 

Déclarer les trois variables de connexion comme suit: 
String jdbcUrl = null;
String userid = null;
String password = null; 

Ces variables seront utilisées dans l'application pour contenir des valeurs fournies par l'utilisateur lors de la connexion pour identifier l'utilisateur et créer une connexion à la base de données. La variable JDBCURL est utilisée pour maintenir l'URL de la base de données. Les variables d'ID utilisateur et mot de passe sont utilisés pour identifier l'utilisateur.
Déclarez une instance de connexion comme suit: 
Connection conn;

Déclarer des variables de connexion et l'objet de connexion 
packagehr;
importjava.sql.Connection;
importoracle.jdbc.pool.OracleDataSource; 
public class DataHandler { 
publicDataHandler() { 
} 
String jdbcUrl = null; 
String userid = null; 
String password = null; 
Connection conn;
}


3.2.5 Création de la méthode de connexion 
Pour se connecter à la base de données, créer une méthode comme suit: 
1. Ajoutez la déclaration de méthode, après la déclaration de connexion: 
public voidgetDBConnection() throwsSQLException

2. Déclarez une instance OracleDataSource comme suit: 
OracleDataSourceds;

3. Entrez la commande suivante pour créer un nouvel objet OracleDataSource: 
ds = new OracleDataSource (); 
4. Définir l'URL de l'objet DataSource: 
ds.setURL(jdbcUrl);

5. Entrez le suivant : 
conn = ds.getConnection(userid,password); 

Ajouter une méthode pour se connecter à la base de données 
packagehr;
importjava.sql.Connection;
importjava.sql.SQLException;
importoracle.jdbc.pool.OracleDataSource; 
public class DataHandler { 
public DataHandler() { 
} 
String jdbcUrl = null; 
String userid = null; 
String password = null; 
Connection conn; 
public void getDBConnection() throws SQLException{ 
OracleDataSource ds; 
ds = new OracleDataSource(); 
ds.setURL(jdbcUrl); 
conn=ds.getConnection(userid,password); 
}
}
6. Compiler la classe.

Chapitre 4 : Affichage des données
4.1. Créer une méthode dans JDeveloper pour afficher les données
Les étapes suivantes vous montrent comment ajouter une méthode à votre classe de DataHandler.java pour afficher les données.
1. Dans la classe  “DataHandler, ajouter:
importjava.sql.Statement;
importjava.sql.ResultSet;
2. Declarer les variables:
Statement stmt;
ResultSetrset;
String query;
String sqlString;
3. Créer la method getAllEmployees utilisée pour récupérer les informations des employés de la base de données.
Public ResultSet getAllEmployees() throws SQLException{ 
4.Appeler la method getDBConnection:
getDBConnection();
5. Utiliser la méthode createStatement et définir le type ResultSet. Spécifier read-only, scroll-sensitive ResultSet pour le type:
stmt = conn.createStatement(ResultSet.TYPE_SCROLL_SENSITIVE, ResultSet.CONCUR_READ_ONLY);
6. Définir la “query” pour récupérer les informations de la table Employees :
query = "SELECT * FROM Employees ORDER BY employee_id";
System.out.println("\nExecuting query: " + query);

7.Exécuter “query” and récupérer les resultats dans ResultSetcomme suit:
rset = stmt.executeQuery(query); 

8.Retourner l’object ResultSet:
returnrset;.

9. Faire “Save” pour le travail.

4.2 Créer les pages JSP
HRApp application utilise “JavaServer Pages (JSP) technology” pour afficher les informations. 
La technologie JSP fournit un moyen simple et rapide pour créer un server-indépendant et une Platform indépendante et dynamique Web. La page  JSP a l’extension .jsp.
4.2.1 Créer une simple page JSP
Les étapes suivantes décrivent comment créer une page JSP simple:

  1. Dans le Navigateur application, cliquez-droit sur ”Projet” et choisir “New”. 
2. Sélectionnez “All Technologies”. 
3. Sélectionnez JSP. 
4. Dans la liste des éléments, sélectionnez JSP et cliquez sur OK. La boîte de dialogue JSP s'affiche. 
5. Sur l'écran du fichier JSP, entrez un nom pour la page JSP et sélectionnez page JSP. 
6. Sur l'écran JSP Créer, entrez un nom pour la page JSP et cliquez sur OK. La nouvelle page s'ouvre dans la JSP / HTML Visual Editor et est prêt pour vous de commencer à ajouter du texte et des éléments de votre page web.
4.2.2 Ajouter “Static Content” à la Page JSP:

JDeveloper fournit la palette de composants et l'inspecteur des propriétés sur le côté droit de la JSP/HTML Visual Editor. Vous pouvez également utiliserl'éditeur de code source JSPen cliquant sur « Source Editor ». La palette de composants vous permet d'ajouter des composants à la page et l'Inspecteur des propriétés vous permet de définir les propriétés des composants.

 
Les étapes suivantes montrent comment vous pouvez ajouter du texte à la page « employees.jsp ». Visual Editor est utilisé pour modifier la page JSP. 

1. Dans employees.jsp ouvrir« Visual Editor », en haut de votre page, faire entrez « HR Application ». Dans la liste des styles en haut de la page sélectionnez Heading 2. 

2. De la même manière, sur une nouvelle ligne, ajouter « Employee Data ».
4.2.3 Ajouter un Style à la Page JSP

Vous pouvez ajouter style à la page comme suit: 
1.Dans« employees.jsp » ouvert dans Visual Editor, cliquez sur la liste dans « Component Palette », et sélectionnez CSS. 
2.Dans la liste CSS, faites glisser JDeveloper sur votre page. Sélectionnez la feuille de style, il est ajouté à votre page et formater la page avec les styles de JDeveloper.

 

4.3 Ajouter un contenu dynamique à  la page JSP: Résultats de la requête de base de données

Cette section comprend les sous-sections suivantes:
■ Ajouter un JSP useBean Tag pour initialiser la classe DataHandler
■Créer Result Set 
■Ajouter une table à la page JSP pour afficher Result Set
4.3.1 Ajouter un JSP useBean Tag pour initialiser la classe DataHandler
1.Ouvrir employees.jsp dans Visual Editor. 
2. Dans Component Palette, sélectionner JSP puis UseBean. Ensuite, faites glisser et déposez-le sur votre page JSP
3. Dans Insert UseBean, faire entrer empsbean comme ID, and for the Class, sélectionner the hr.DataHandler, sélectionnez la classe « hr.DataHandler ».Dans “Scope” choisir “session”, laisser le “Type et “BeanName” vide. 
4. Cliquer sur OK pour créer un tag dans la page.

 

4.3.2 Créer Result Set
The following steps describe how you can add a scripting element to your page to call the getAllEmployees method and hold the result set data that is returned. This query is defined in the DataHandler class, and initialized in the page by using the jsp:useBean tag.
Lesétapes suivantes décrivent commentvous pouvez ajouterun élémentde scriptà votre page pour appeler la méthode getAllEmployees et contenir le résultat retourné des données fixes. Cette requête est définie dans la classe de DataHandler, et initialisé dans la page en utilisant la balise jsp:useBean.
1. Ouvrir la page employees.jsp dans Visual Editor. Sélectionner Scriptlet and glisser et déposez-le sur la page JSP à côté de useBean.
2. Dans “Insert Scriptlet”, écrire le code suivant, pour appeler la méthode getAllEmployees and réaliser l’objet ResultSet:
ResultSetrset;
rset = empsbean.getAllEmployees();
Cliquer sur OK. La représentation du scriptlet est affichée dans la page.

 


4.3.3 Ajouter une Table à la Page JSP pour afficher Result Set

1. Dans employees.jsp, positionner le curseur après le  scriptlet et dans HTML Component Palette, sélectionner “Table”.
2. Dans Insert Table, spécifier 1 ligne and 6 colonnes.
3. Dans le tableau, faire entrer le titre de chaque colonne: First Name, Last Name, Email, Job, Phone, Salary. 
4. Ajouter un élément de script pour la sortie, cette fois pour afficher les valeurs renvoyées pour chacune des colonnes de la table. Pour le faire, sélectionnez la table comme suit. Placez le curseur sur la bordure supérieure de la table, puis cliquez sur l'image lorsque le curseur se transforme en une image à la table. De la palette de composants JSP Component Palette, sélectionnez Scriptlet.
5. Dans Insert Scriptlet, faire enter:
while (rset.next ()) 
{ 
out.println("<tr>"); 
out.println("<td>" + 
rset.getString("first_name") + "</td><td> " + 
rset.getString("last_name") + "</td><td> " +
rset.getString("email") + "</td><td> " + 
rset.getString("job_id") + "</td><td>" + 
rset.getString("phone_number") + "</td><td>" + 
rset.getDouble("salary") + "</td>"); 
out.println("</tr>"); 
} 
6.Click OK.
La page JSP est crée.

 
4.4 Filtrage de la requête Result Set
4.4.1 Créer une Méthode Java pour filtrer les résultats:
Les étapes suivantes décrivent comment vous pouvez créer la méthode getEmployeesByName. Cette méthode permet aux utilisateurs de filtrer les employés par leur prénom ou le nom :
1. Dans le navigateur de l’application, ouvrir la classe DataHandler.java dans  Java Visual Editor.
2. Après la méthode getAllEmployees, déclarer la  méthode getEmployeesByNamecomme suit:
publicResultSetgetEmployeesByName(String name) throws SQLException {
}
3. Dans le corps de la méthode, ajoutez le code suivant pour convertir le nom en majuscules:
name = name.toUpperCase();
4. Appeler la méthode suivante pour connecter à la base de données:
getDBConnection();
5. Spécifier le type ResultSet type et créer :
stmt = conn.createStatement(ResultSet.TYPE_SCROLL_SENSITIVE, 
ResultSet.CONCUR_READ_ONLY);
query =
"SELECT * FROM Employees WHERE UPPER(first_name) LIKE \'%" + name + "%\'" +
" OR UPPER(last_name) LIKE \'%" + name + "%\' ORDER BY employee_id";
6. Afficher un message:
System.out.println("\nExecuting query: " + query);
7. Exécuter la requête et retourner le résultat:
rset = stmt.executeQuery(query);
returnrset; 
8 Faire Save pour le document et compiler.
4.4.2 Ajouter la commande “Filter”à la page JSP
1. Dans la page employees.jsp affichée dans Visual Editor, positionner le curseur entre le useBean tag and le scriptlet.
2. Dans la page HTML, sélectionner Form du Component Palette.
3. Dans Insert Form, sélectionneremployees.jsp. 
4. Dans la page HTML, accédez à des champs de texte. Sélectionnez-le et faites-le glisser et déposez-le à l’intérieur de la Form. DansInsert Test Field, faire entrer « query » comme valeur du champ Nom et cliquez sur OK. Ce champ permet aux utilisateurs d'entrer des critères de filtrage.
5. Ajouter le texte suivant:
Filter by Employee name:
6. Dans la page HTML, faites défiler jusqu'au boutton Button « Submit”. Sélectionner le boutton et déposer-le à l’intérieur de la Form.
7. Dans “Insert Submit Button”, laisser le Nom vide et faire enter « Filter » dans le champ de valeur de Value puis OK.

 
4.4.3 Afficher les informations filtrées JSP Page
Dans les étapes suivantes, vous ajoutez le code au scriptlet dans le fichier employees.java pour lui permettre d'utiliser la méthode de getEmployeesByName. Cette méthode est utilisée uniquement si un utilisateur soumet une valeur pour filtrer les résultats. Si ce critère de filtre n'est pas spécifié, la méthode getAllEmployees est utilisée.
1.Ouvrir employees.jsp dans Visual Editor.
2. Cliquersur la Scriptlet pour ouvrir “Properties”. Modifier le code comme suit:
ResultSetrset;
String query = request.getParameter("query");
if (query != null && query != null) 
rset = empsbean.getEmployeesByName(query);
else
rset = empsbean.getAllEmployees();
3.Cliquer sur OK et faire “Save”.

 



Chapitre 5: Mise à jour des Données
5.1 Créer un JavaBean
Créer un JavaBean pour l’application comme suite:
- Créer un JavaBean dans JDeveloper
- Définir les propriétés et les méthodes  JavaBean 
5.1.1Créer un JavaBean dans JDeveloper
Pour créer un JavaBean, :
1. Right-click sur le projet View, et du menu, cliquer sur “New”.
2. Dans “New Gallery” choisir “All Technologies”.
3. Dans la catégorie “General” selectionner JavaBeans. De la list, selectionner Bean. Cliquer su OK.
Dans “Create Bean”, faire enter “Employee” comme le nom, hr comme le package, et «java.lang.Object » dans le champ “Extends”. Cliquer OK pour créer un bean.
5. Employee.java file doit contenir le code suivant:
packagehr; 
public class Employee { 
public Employee(){ 
} }
5.1.2 Définir les propriétés et les méthodes de JavaBean 
Dans JavaBean, créer un champ pour chaque colonne dans la table « Employees », et les méthodes (get et set méthodes) pour chaque champ.
1.Ajouter une instruction “import” pour java.sql.Date :
importjava.sql.Date;
2. Ajouter un champ à la classe “Employee” pour chacune des colonnes de la table “Employees”. Chaque champ est privé, et le type est comme suite: 
private Integer employeeId; 
private String firstName; 
private String lastName; 
private String email; 
private String phoneNumber; 
private Date hireDate; 
private String jobId; 
private Double salary; 
private Double commissionPct; 
private Integer departmentId;
3.Cliquer sur la page “Source Editor” et sélectionner “Generate Accessors” du menu. Dans “Generate Accessors” sélectioner le haut niveau de “Employee node” qui est marqué et aussi pour tous les champs. Cliquer sur OK. 

 

public class Employee { 
public Employee() { } 
private Integer employeeId; 
private String firstName; 
private String lastName; 
private String email; 
private String phoneNumber; 
private Date hireDate; 
private String jobId; 
private Double salary; 
private Double commissionPct; 
private Integer departmentId; 
public void setEmployeeId(Integer employeeId) { 
this.employeeId = employeeId; 
} 
public Integer getEmployeeId() { 
returnemployeeId; } 
public void setFirstName(String firstName) {
this.firstName = firstName; }
public String getFirstName() { 
returnfirstName; }
public void set DepartmentId(Integer departmentId) { 
this.departmentId = departmentId;} 
public Integer getDepartmentId() { 
return departmentId; 
}}

5.2 Mise à jour des données  de la  classe Java
Vous verrez comment faire cela dans les sections suivantes:
■Créer une méthode pour identifier le dossier de l'employé 
■ Créer une méthode pour mettre à jour les données des employés 
■ Ajouter un lien pour accéder à une page de mise à jour 
■ Créer une page JSP pour modifier les données des employés 
■ Créer une page JSP pour gérer une action de mise à jour

5.2.1 Créer une Méthode pour identifier le dossier de l’employé

La méthode que vous créez dans ces étapes est utilisée pour trouver l'enregistrement d'un employé en particulier. Il est utilisé quand un utilisateur veut éditer ou supprimer un employé, et sélectionner un lien pour l'employé sur la page Employee.java. 


Dans la classe DataHandler, déclarer une nouvelle méthode qui identifie le dossier de l'employé pour être mis à jour:

public Employee findEmployeeById(int id) throws SQLException { 
}
Dans le corps de cette méthode, créer une nouvelle instance appelé  « selectedEmp»
Employee selectedEmp = new Employee();
4.Connect to the database.
getDBConnection();
5. Créez un objet, définir un type ResultSet, et formuler la requête. 
stmt = conn.createStatement(ResultSet.TYPE_SCROLL_SENSITIVE, 
ResultSet.CONCUR_READ_ONLY);
query = "SELECT * FROM Employees WHERE employee_id = " + id;
System.out.println("\nExecuting: " + query);
6.Exécuter la requête et utiliser l’objet ResultSet qui contient le résultat.
rset = stmt.executeQuery(query);
7.Utiliser le résultat retourné dans “rset” pour remplir lechamps des employés en utilisant les methods bean. 
while (rset.next()) { 
selectedEmp.setEmployeeId(new Integer(rset.getInt("employee_id"))); 
selectedEmp.setFirstName(rset.getString("first_name")); 
selectedEmp.setLastName(rset.getString("last_name")); 
selectedEmp.setEmail(rset.getString("email")); 
selectedEmp.setPhoneNumber(rset.getString("phone_number")); 
selectedEmp.setHireDate(rset.getDate("hire_date")); 
selectedEmp.setSalary(new Double(rset.getDouble("salary"))); 
selectedEmp.setJobId(rset.getString("job_id"));
}
8.Retourner l’object.
Return selectedEmp;

5.2.2 Créer une méthode pour mettre à jour les données des employés
1.Ouvrir la classe DataHandler.
2.Déclarer une méthode updateEmployee comme suite:
public String updateEmployee(intemployee_id, String first_name, 
String last_name, String email, 
String phone_number, String salary, 
String job_id) throws SQLException { 
}
3. Dans le corps de la méthode, créer une instance de l’Employée bean, contenant les détails de l’employé choisi:
Employee oldEmployee = findEmployeeById(employee_id);
4. Connecter à la base de donnée
getDBConnection();
5.Créer un objet Statement et spécifier le type ResultSet.
stmt = conn.createStatement(ResultSet.TYPE_SCROLL_SENSITIVE, 
ResultSet.CONCUR_READ_ONLY);
6.Créer un “StringBuffer” pour accumuler les détails de SQL UPDATE :
StringBuffer columns = new StringBuffer( 255 );
7. Les code suivant controle si le premier nom de la variable a changé, et si c'est le cas, ajouter des détails à la SQL dans le StringBuffer qui sera utilisé pour mettre à jour la base de données:
if ( first_name != null &&
!first_name.equals(oldEmployee.getFirstName() ) ) 
{ columns.append( "first_name = '" + first_name + "'" ); }
if ( last_name != null &&
!last_name.equals(oldEmployee.getLastName() ) ) { 
if ( columns.length() > 0 ) { 
columns.append( ", " ); 
} columns.append( "last_name = '" + last_name + "'" ); }
Use the samecode logic to check for changes made to email, and phone_number.
For the salary field, obtain a String value to add to the StringBuffer as follows: 
if ( salary != null &&
!salary.equals(oldEmployee.getSalary().toString() ) ) { 
if ( columns.length() > 0 ) { 
columns.append( ", " ); } 
columns.append( "salary = '" + salary + "'" );
8.Construire une instruction SQL UPDATE en utilisant les informations dans le StringBuffer et l'exécuter: 
if ( columns.length() > 0 ) 
{ sqlString = "update Employees SET " + columns.toString() + 
" WHEREemployee_id = " + employee_id;
System.out.println("\nExecuting: " + sqlString); 
stmt.execute(sqlString); } 
else { System.out.println( "Nothing to do to update Employee Id: " + 
employee_id); }
9. Retourner "success".
return "success";

Le Code doit être comme suite :
public String updateEmployee(intemployee_id, String first_name, 
String last_name, String email, 
String phone_number, String salary, 
String job_id) throws SQLException { 
Employee oldEmployee = findEmployeeById(employee_id); 
getDBConnection(); 
stmt = conn.createStatement(ResultSet.TYPE_SCROLL_SENSITIVE, 
ResultSet.CONCUR_READ_ONLY); 
StringBuffer columns = new StringBuffer( 255 ); 
if ( first_name != null &&
!first_name.equals(oldEmployee.getFirstName() ) ) 
{ columns.append( "first_name = '" + first_name + "'" ); } 
if ( last_name != null &&
!last_name.equals(oldEmployee.getLastName() ) ) { 
if ( columns.length() > 0 ) { 
columns.append( ", " ); 
} columns.append( "last_name = '" + last_name + "'" ); } 
if ( email != null &&
!email.equals(oldEmployee.getEmail() ) ) { 
if ( columns.length() > 0 ) { 
columns.append( ", " ); } 
columns.append( "email = '" + email + "'" ); 
} if ( phone_number != null &&
!phone_number.equals(oldEmployee.getPhoneNumber() ) ) { 
if ( columns.length() > 0 ) { 
columns.append( ", " ); } 
columns.append( "phone_number = '" + phone_number + "'" ); }
if ( salary != null &&
!salary.equals(oldEmployee.getSalary().toString() ) ) { 
if ( columns.length() > 0 ) { 
columns.append( ", " ); }
columns.append( "salary = '" + salary + "'" ); } 
if ( job_id != null &&
!job_id.equals(oldEmployee.getJobId() ) ) { 
if ( columns.length() > 0 ) { 
columns.append( ", " ); } 
columns.append( "job_id = '" + job_id + "'" ); } 
if ( columns.length() > 0 ) 
{ sqlString = 
"UPDATE Employees SET " + columns.toString() + 
" WHEREemployee_id = " + employee_id; 
System.out.println("\nExecuting: " + sqlString); 
stmt.execute(sqlString); } 
else
{ System.out.println( "Nothing to do to update Employee Id: " + 
employee_id); }
return "success";}
5.2.3 Ajouter un lien pour accéder à une page de mise à jour
1.Ouvrir employees.jsp dans Visual Editor.
2.Ajouter une colonne à la table. Pour faire cela, positionner le curseur au dernier colonne de la table, cliquer et sélectionner Table du menu, puis choisir “Insert Rows Or Columns” puis choisir “Columns”
3.La colonne ajoutée contiendra le lien qui mène à une page séparée ou  les employés sélectionner peuvent être édités. Pour fair cela cliquer sur le “scriptlet” dans la table Employees table, et afficher Scriptlet Properties.
4.Modifier le scriptlet pour inclure un lien à la page edit.jsp comme suite:
while (rset.next ()) 
{ out.println("<tr>"); 
out.println("<td>" + 
rset.getString("first_name") + "</td><td> " + 
rset.getString("last_name") + "</td><td> " + 
rset.getString("email") + "</td><td> " + 
rset.getString("job_id") + "</td><td>" + 
rset.getString("phone_number") + "</td><td>" + 
rset.getDouble("salary") + 
"</td><td><a href=\"edit.jsp?empid=" + rset.getInt(1) + 
"\">Edit</a></td>"); 
out.println("<tr>"); 
}
5.Saveemployees.jsp
 




5.2.4 Créer la Page JSP pour modifier les données des employés 
Dans cette section, vous allez créer le fichier edit.jsp qui permet aux utilisateurs de mettre à jour un dossier de l'employé.
1.Créer one nouvelle page JSP and nommer le edit.jsp. Accepter toutes les autres valeurs par défaut. 
2.Nommer la page “HR Application”.
3.Ecrire au-dessous “Edit Employee Record”
4.Ajouter le style JDeveloper à la page."
5.Ajouter une balise jsp:usebean. Entrer “empsbean” dans “ID”, “hr.DataHandler” dans “Class”  et “session” dans Scope, puis cliquer sur OK.
6.Positionner le cursor après “useBean” et ajouter un autre jsp:usebean. Cette fois faire entrer “employee” dans ID, “ hr.Employee” dans “class”, et “page” dans “Scope”. Cliquer sur OK. 
7.Ajouter un Scriptlet à la page. Le code de scriptlet transmet l'ID de l'employé à la méthode findEmployeeById et récupère les données à l'intérieur de l'employé bean. Entrez le code suivant dans Insert Scriptlet. 
Integer employee_id = new Integer(request.getParameter("empid"));
employee = empsbean.findEmployeeById(employee_id.intValue());
8.Ajouter une forme à la page. Dans “Insert Form”, ajouter “update_action.jsp” dans le champ “Action”. 
9. Ajouter une Table à la page. 
10. Dans la première colonne, faire entrer les titres, chacune sur une ligne: First Name, Last Name, Email, Phone, Job, Monthly Salary.
11.Faites glisser un champ caché de la page HTML , déposez-le dans la deuxième colonne, à côté de la première rubrique Nom. Dans la boîte de dialogue ajouter le  Champ masqué, faire entrez « employee_id » dans le nom de la propriété et « <% = employee.getEmployeeId ()%> » dans la valeur.
12. Faire glisser un Text Field Field à la colonne, à côté de la dernière rubrique “First Name”.  Dans “Insert Text Field”, faire enter first_name dans le champ “Name”et “<%= employee.getFirstName() %>” dans le champ Value. Cliquer sur OK.
13. Faite Glisser un second Text Field à la colonne, à côté de la dernière rubrique “Last Name”. Dans “Insert Text Field” faire enter “last_namedans le champ “Name” field, et “<%= employee.getLastName() %>” dans Value. Cliquer sur OK.

14.De la même façon, ajouter des champs adjacents à chacune des titres de colonne restantes « email, phone_number, job_id, et salary » comme les noms de champ et la méthode de lecture correspondante. 
15. Ajouter un button “Submit” à la forme, au-dessous de la table. Faire entrer “Update” comme sa Valeur.
16.Faire Save pour l’application. 
edit.jsppage

 



5.2.5 Création d'une page JSP pour une action de mise à jour  

1. Créez une nouvelle page JSP «  update_action.jsp ».  Acceptez toutes les autres valeurs par défaut. 
2. Faite Glisser « Page Directive » de la page JSP sur la page. Dans la boîte de dialogue insérer « Page Directive », importer java.sql.ResultSet.
 
3.Ajouter un jsp:usebean. Faire enter “empsbean” dans “ID”, “hr.DataHandler” dans “Class”, et dans “Scope” ajouter “session”, et cliquer sur OK.
4. Ajouter un Scriptlet à la page. Faire enter le code suivant au Scriptlet « Insert »:
Integer employee_id = new Integer(request.getParameter("employee_id"));
String first_name = request.getParameter("first_name");
String last_name = request.getParameter("last_name");
String email = request.getParameter("email");
String phone_number = request.getParameter("phone_number");
String salary = request.getParameter("salary");
String job_id = request.getParameter("job_id");
empsbean.updateEmployee(employee_id.intValue(), first_name, last_name, email, phone_number, salary, job_id );
5.Faite glisser une balise jsp: “Forward tag” vers le haut de la page. Dans “Forward”, insérer employees.jsp dans la propriété de la page.
6. Faire “Save”.


 







 

Les mêmes étapes doivent être faits pour “Request”:
-	La classe Java “Request.Java”
-	Les pages Web:
o	Requests.jsp
o	InsertRequest.jsp
o	InsertRequest_action.jsp
o	DeleteRequest_action.jsp 
o	EditRequest.jsp
o	UpdateRequest_action.jsp


