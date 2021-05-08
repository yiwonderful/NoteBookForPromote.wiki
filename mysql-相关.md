## field 排序和case when 排序
* `select * from moc_api_venue_list `
* `where name !='' `
* `order by FIELD(name,'咸阳奥体中心体育场','西北大学长安校区体育馆','安康市体育馆','延安大学体育馆','西安奥体中心体育场','西安奥体中心') desc`

***

* `select * from moc_api_venue_list order by case name when '西安奥体中心' then 6`
* `when '西安奥体中心体育场' then 5`
* `when '延安大学体育馆' then 4`
* `when '安康市体育馆' then 3`
* `when '西北大学长安校区体育馆' then 2`
* `when '咸阳奥体中心体育场' then 1 end desc; `
> tips: 默认asc排序 函数作用显示不了 用desc 倒叙处理的

## STR_TO_DATE() 和DATE_FORMAT()函数的使用
* `select * from moc_match_test where STR_TO_DATE(matchInterval,'%Y-%m-%d')<DATE_FORMAT( SYSDATE(),'%Y-%m-%d');`
* > 注意字段类型的转化

***

## VARIABLES 查找默认配置修改生效与否
* `show VARIABLES like 'lower_case_table_names'`

***

