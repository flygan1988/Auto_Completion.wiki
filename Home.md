Welcome to the Auto_Completion wiki!
# Pre-Requisites
1. hadoop platform
2. XAMP [download here](http://ampps.com/download)

# Set up WebServer and MySql
when downloaded XAMP, start apache and Mysql

![](https://github.com/flygan1988/Auto_Completion/blob/master/XMAP.jpg)

Note:
1.You should create a database named test and a table(starting_phrase varchar, following_word varchar, count int) in test.
2.You should let MySql be operated by remote clients.

# Upload source code to hadoop and set up running environment
1.Create input path
hdfs dfs -mkdir -p input

2.Put all the files in input
hdfs dfs -put *.txt input

3.Create MySql Connector jar path
hdfs dfs -mkdir /mysql

4.Put MySql Connector in /mysql
hdfs dfs -put mysql-connector-java-bin.jar /mysql

5.Modify Source Code (according to your ip and database configuration)
DBConfiguration.configureDB(conf2,
 "com.mysql.jdbc.Driver", // driver class
 "jdbc:mysql://192.168.1.5:3306/test", // db url
 "root", // user name
 “root”); //password

job2.addArchiveToClassPath(new Path(“/mysql/mysql-connector-java-5.1.39-bin.jar”));

6.Compile Source Code
$ hadoop com.sun.tools.javac.Main *.java
$ jar cf jarname.jar *.class

7.Run Project
$ hadoop jar jarname.jar com/fiu/autocompletion/Driver input output 2 3 4 
  2:ngram_size 
  3:threashold_size, current word's count<threashold will be discarded
  4:following_word_size, the most n frequent following words

8.Check if the data has written to the database
![](https://github.com/flygan1988/Auto_Completion/blob/master/MySqlResult.jpg)

# Final Result
![](https://github.com/flygan1988/Auto_Completion/blob/master/QQ截图20160920013517.jpg)
