<script type="text/javascript" src="Untitled-3.js"></</span>script>
<style>
*{
 margin: 0px;
 padding: 0px;
 border:0px;
}
#nav{
 width: 200px;
 margin: 0px;
 padding: 0px;
 font-size: 14px;
 line-height: 30px;
}
#nav li{
 width: 180px;
 padding-left: 20px;
 padding-bottom: 1px;
 list-style-image: none;
 list-style-type: none;
 background-color: #FFFFFF;
 float: left;
}
#nav a{
 padding-left: 20px;
 background-color: #BFBFBF;
 display: block;
 text-decoration: none;
}
#nav a:hover {
 background-color: #FF9175;
}
#nav li ul{
 padding-top: 1px;
 list-style-image: none;
 list-style-type: none;
}
#nav li li{
 padding-left: 0px;
}
#nav ul a{
 background-color: #EBEBEB;
}
.cx {
 display:none;
 visibility:hidden;
}
.ex {
 display:inherit;
 visibility:inherit;
}
</style>
</head>
<body>
<div
id="Parent">
<ul
id="nav">
<li><a
href="javascript:void(0);"
onclick="doMenu(this)">菜单1</a>
 <ul>
 
<li><a
href="javascript:void(0);">菜单1_1</a></li>
 
<li><a
href="javascript:void(0);">菜单1_2</a></li>
 </ul>
</li>
<li><a
href="javascript:void(0);"
onclick="doMenu(this)">菜单2</a>
 <ul>
 
<li><a
href="javascript:void(0);">菜单2_1</a></li>
 
<li><a
href="javascript:void(0);">菜单2_2</a></li>
 </ul>
</li>
<li><a
href="javascript:void(0);"
onclick="doMenu(this)">菜单3</a>
 <ul>
 
<li><a
href="javascript:void(0);">菜单3_1</a></li>
 
<li><a
href="javascript:void(0);">菜单3_2</a></li>
 </ul>
</li>
</ul>
</div>
</body>
<script type="text/javascript">
function doMenu(obj){
 var items=obj.parentNode.getElementsByTagName_r("ul");
 var itmUl;
 if(items.length>0){
  itmUl=items[0];
 }
 if(itmUl.className!="ex"){
  cxAll();
  itmUl.className="ex";
 }else{
  itmUl.className="cx";
 }
}
function statUp(){
 cxAll();
 //var ulDom=document.getElementByIdx_x_x_x("nav");
 //var items=ulDom.getElementsByTagName_r("ul");
}
function cxAll(){
 var ulDom=document.getElementByIdx_x_x_x("nav");
 var items=ulDom.getElementsByTagName_r("ul");
 for (var i=0;i<</span>items.length;i++)
 {
  items[i].className="cx";
 }
 }
  statUp();
  </script>
   