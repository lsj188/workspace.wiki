
* 

```
hive> insert into table test
    > partition (age='25')
    > select id, name, tel
    > from wye;
```