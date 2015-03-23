1、已有功能：
（1）随机生成初始化类；
（2）指定特定属性值，生成类，仅支持有默认构造器的javaBean；
（3）测试dozer文件并生成测试报告，支持三种测试方式：
    a、指定测试文件以及测试类
    b、指定测试文件夹/文件
    c、不指定，默认扫描工程下dozermap目录
（4）应使用类似swagger的接入方式内嵌至应用中，而不是使用上传测试jar文件的方式，因为没法获取到jar中的其他信息，没法new对象，也没法获取配置的dozer xml；

2、TODO List：
（1）项目一期：页面搭建，包含源类、目标类、map-id以及测试报告的页面配置和展示；DATE：2015-03-12
（2）支持annotation的扫描测试配置

3、BUG：
（1）T instance = inputClass.getConstructor().newInstance();代码中该函数，仅支持默认构造器，如果javaBean中不含有默认构造方法，该函数执行会抛异常。