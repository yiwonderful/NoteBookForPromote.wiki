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