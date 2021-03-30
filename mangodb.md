## 批量替换sql
`db.Article.find({'Simage':{'$regex': /file.zhlt.gov.cn:81/ }}).forEach( 
    function(item) {
        var tmp = String(item.Simage)
        tmp = tmp.replace('file.zhlt.gov.cn:81','ltzhcs.lintong.gov.cn:81')
        if (tmp == null){
            print(item.Simage)   
        }
        item.Simage = tmp ;
         db.Article.save(item);
    } 
  ););`