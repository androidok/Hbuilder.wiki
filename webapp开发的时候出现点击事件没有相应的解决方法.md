在webapp的开发的时候，在编写的时候出现了点击事件不能起作用，即使写的代码一样，这个的主要原因是我们把点击事件的标记写错，把tap写成了tab，所以无论怎么写都是没有办法执行点击事件的 
错误的代码：
mui('.mui-segmented-control').on('tab','.mui-control-item',function(){
				 	var item = this;
				 	//根据点击的第几项获取相应的
				 	console.log(item.getAttribute('href').substring(9));
				 	console.log("触发了点击事件”");
				 })

正确的代码：
mui('.mui-segmented-control').on('tap','.mui-control-item',function(){
				 	var item = this;
				 	//根据点击的第几项获取相应的
				 	console.log(item.getAttribute('href').substring(9));
				 	console.log("触发了点击事件”");
				 })

错误的原因就是on后面的按钮标记写错了，把tap写成了tab。
