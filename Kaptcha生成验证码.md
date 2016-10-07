###Kaptcha生成验证码
   Kaptcha是一个非常实用的验证码生成工具，可灵活配置
##Maven配置
      <!-- 生成图片验证码开源组件Kaptcha依赖包  -->
      <!-- https://mvnrepository.com/artifact/com.github.penggle/kaptcha -->
	  <dependency>
		<groupId>com.github.penggle</groupId>
		<artifactId>kaptcha</artifactId>
		<version>2.3.2</version>
	 </dependency>
##Spring管理配置
    <bean id="captchaProducer" class="com.google.code.kaptcha.impl.DefaultKaptcha">
		<property name="config">
			<bean class="com.google.code.kaptcha.util.Config">
				<!--通过构造函数注入属性值 -->
				<constructor-arg type="java.util.Properties">
					<props>
						<prop key=""></prop>
						<!-- 验证码宽度 -->
						<prop key="kaptcha.image.width">90</prop>
						<!-- 验证码高度 -->
						<prop key="kaptcha.image.height">36</prop>
						<!-- 生成验证码内容范围 -->
						<prop key="kaptcha.textproducer.char.string">0123456789abcdefghijklmnopqrstuvwxyz</prop>
						<!-- 验证码个数 -->
						<prop key="kaptcha.textproducer.char.length">4</prop>
						<!-- 是否有边框 -->
						<prop key="kaptcha.border">yes</prop>
						<!-- 边框颜色 -->
						<prop key="kaptcha.border.color">105,179,90</prop>
						<!-- 边框厚度 -->
						<prop key="kaptcha.border.thickness">1</prop>
						<!-- 验证码字体颜色 -->
						<prop key="kaptcha.textproducer.font.color">black</prop>
						<!-- 验证码字体大小 -->
						<prop key="kaptcha.textproducer.font.size">33</prop>
						<!-- 验证码所属字体样式 -->
						<prop key="kaptcha.textproducer.font.names">Arial, Courier</prop>
						<!-- 干扰 -->
						<prop key="kaptcha.noise.impl">com.google.code.kaptcha.impl.NoNoise</prop>
						<!-- 干扰线颜色 -->
						<prop key="kaptcha.noise.color">blue</prop>
						<!-- 验证码文本字符间距 -->
						<prop key="kaptcha.textproducer.char.space">3</prop>
						<!-- 验证码背景颜色渐进 -->
						<prop key="kaptcha.background.clear.from">white</prop>
					</props>
				</constructor-arg>
			</bean>
		</property>
	</bean>
##服务端生成验证码
  调用 captchaProducer.createText() 方法生成验证码内容，调用captchaProducer.createImage(String captcha)方法生成验证码图片