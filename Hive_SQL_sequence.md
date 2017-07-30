***
* SQL执行顺序
  * SQL语言中第一个被处理的子句是FROM子句。每个步骤会产生一个虚拟表，该虚拟表被用作下一个步骤的输入(中间表)。虚拟表对调用者不可用。只是左后生成表才会返回给调用者。如果没有在查询中指定某一子句，将跳过相应步骤。

```
  (8)SELECT (9)DISTINCT (11)<TOP NUM><SELECT LIST> 
  (1) FROM <LEFT_TABLE>
  (3) <JOIN_TYPE> JOIN <RIGHT_TABLE>
  (4) ON<JOIN_CONDITION>
  (2) WHERE <WHERE_CONDITION>
  (5) GROUP BY<GROUP BY_CONDITION>
  (6) WITH<COLUBE | ROLLUP>
  (7) HAVING<HAVING_CONDITION)
  (10)ORDER BY<ORDER_BY_LIST>

```

    * FROM：对FROM子句中的前两个表执行笛卡尔积，生成虚拟表VT1
    * ON：对VT1应用ON筛选器，只有那些使<JOIN_CONDITION>为真的行才被插入VT2
    * OUTER(JOIN)：如果指定了OUTER JOIN(左外连接、右外连接)，保留未找到匹配行作为外部行添加到VT2生成VT3，如果FROM子句包含两个以上的表，则对上一个连接生成的结果表和下一个表重复执行步骤1到步骤3，直到处理完成所有表为止。
    * WHERE：对VT3应用WHERE筛选器，只有使<WHERE_condition>为true的行才被插入VT4。
    * GROUP BY：按GROUP BY 子句中的列列表对VT4中的行分组，生成VT5。


***