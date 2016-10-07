## Grpahics创建二维码
    /**
	 * Graphics生成验证码
	 * @param request
	 * @param response
	 * @throws Exception
	 */
	private void createCodeByGraphics(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// 定义BufferedImage
		BufferedImage bi = new BufferedImage(68, 22, BufferedImage.TYPE_INT_RGB);

		//绘图类
		Graphics graphics = bi.getGraphics();
		//画一个矩形框
		Color color = new Color(200, 150, 255);//矩形框颜色
		graphics.setColor(color);
		graphics.fillRect(0, 0, 68, 22);

		// 生成图片内容
		char[] chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890".toCharArray();
		Random random = new Random();
		int len = chars.length;
		int index = 0;
		StringBuffer sb = new StringBuffer();
		for (int i = 0; i < 4; i++) {
			index = random.nextInt(len);
			// 生成颜色
			graphics.setColor(new Color(random.nextInt(100), random.nextInt(80), random.nextInt(255)));
			graphics.drawString(chars[index] + "", (i * 15) + 3, 18);//填充文字
			sb.append(chars[index]);
		}

		// 放到session中,用于验证
		request.getSession().setAttribute("checkcode", sb.toString());

		// 图片输出
		ImageIO.write(bi, "JPG", response.getOutputStream());
	}