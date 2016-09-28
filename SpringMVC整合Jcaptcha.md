#开源组件Jcaptcha生成验证码
    Jcaptcha是一个生成图形验证码的Java开源组件，常与Spring组合使用

#SpringMVC中使用Jcaptcha
##maven依赖
    <dependency>
      <groupId>com.octo.captcha</groupId>
      <artifactId>jcaptcha-all</artifactId>
      <version>1.0-RC6</version>
    </dependency>
    考虑按需对依赖进行增减
##将Jcaptcha的Bean加入Spring管理
    增加spring-jcaptcha.xml配置文件。
##服务端生成验证码
   调用GenericManageableCaptchaService.getImageChallengeForID(request.getSession().getId(),request.getLocal())
   返回BufferedImage，并将验证码内容存入到Session中
##服务端验证验证码
   调用GenericManageableCaptchaService.validateResponseForID(request.getSession().getId(),code)验证
