Session将sql()内的字符串转换成SQL语句用。

    session.sql("use schema").execute();

较长的语句可以进行切割

    session.sql("select book_id, book_name, category, author " 
                "from bookinfo" 
                " inner join bookcategory" 
                " on bookinfo.book_category_id = bookcategory.category_id" 
                " where book_category_id =" 
                " (select category_id from bookcategory where category = '软件工程')")
            .execute() ;

### 动态入参

- 字符串拼接
- 数据绑定
- 自定义变量

#### 1.字符串拼接

    session.sql("use " + std::string(SCHEMA)).execute();

#### 2.数据绑定

    session.sql("select book_id, book_name, category, author " 
                "from bookinfo" 
                " inner join bookcategory" 
                " on bookinfo.book_category_id = bookcategory.category_id" 
                " where book_category_id =" 
                " (select category_id from bookcategory where category = '?')")
            .bind("软件工程")
            .execute();

#### 3.自定义变量

    session.sql("SET @category_name = ?").bind(category_name).execute();
    session.sql("select book_id, book_name, category, author " 
                "from bookinfo" 
                " inner join bookcategory" 
                " on bookinfo.book_category_id = bookcategory.category_id" 
                " where book_category_id =" 
                " (select category_id from bookcategory where category = @category_name)")
            .execute() ;
