#开源组件Jcaptcha生成验证码
    Jcaptcha是一个生成图形验证码的Java开源组件，常与Spring组合使用

#SpringMVC中使用Jcaptcha
##maven依赖
    <dependency>
        <groupId>com.octo.captcha</groupId>
        <artifactId>jcaptcha</artifactId>
        <version>2.0-alpha-1</version>
    </dependency>
##将Jcaptcha的Bean加入Spring管理
    增加spring-jcaptcha.xml配置文件，如下：

