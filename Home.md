* vagrantのMySQLへ外部接続する方法
1. vagrantにSSH接続。  
$ vagrant ssh  

2. MySQLに管理ユーザーでログイン。   
$ mysql --user=root phpms  

3. 接続に使用する権限持ちユーザーを作成する。  
mysql> grant all privileges on *.* to phpms@"192.168.33.11" identified by 'phpms' with grant option;  

4. 各ツールなどから接続する。  
Host：192.168.33.11   
Port：3306  
User:phpms  
Pass:phpms  
DB:MySQL  