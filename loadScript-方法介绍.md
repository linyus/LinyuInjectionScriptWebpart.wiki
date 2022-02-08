//这个方法是同步加载脚本的方法，前面是URL，后面是回调函数

//测试例子
loadScript("https://linyus.sharepoint.com/sites/DevelopSite/SiteAssets/sharepointplus.js",function(){
	loadData();
});

//方法主体
function loadScript(url,callback){
	var script = document.createElement('script');
	script.type = 'text/javascript';
	script.src = url;
	document.body.appendChild(script);

	if(script.readyState){
		script.onreadystatechange = function(){
			if(script.readyState == 'loaded' || script.readyState == 'complete'){
				script.onreadystatechange = null;
				callback();
			}
		}
	}else{
		script.onload = function(){
			callback();
		}
	}
}