## 1. Changes in customSystem.html
#### * Add the code to show breadcrumb in customSystem.html
```
<span id="breadcrumbForPages" class="ms-dialogHidden">`
<!--MS:<asp:SiteMapPath runat="server" SiteMapProviders="" SiteMapProvider="SPContentMapProvider" RenderCurrentNodeAsLink="false" NodeStyle-CssClass="breadcrumbNode" CurrentNodeStyle-CssClass="breadcrumbCurrentNode" RootNodeStyle-CssClass="breadcrumbRootNode" HideInteriorRootNodes="true" SkipLinkText=""/>-->
</span>
```
Add the code as follows
![](https://s12.postimg.org/lzc09du5p/Capture1.png)


#### * Change the contentRow padding to 0px
![](https://s15.postimg.org/64baewxx7/Capture2.png)


## 2. Changes in LTTeamHomePageLayout.aspx
#### * Add or replace the following code under  `<div class="container-fluid">` around line 46
```
<asp:sitemappath runat="server" sitemapproviders="SPSiteMapProvider,SPXmlContentMapProvider" rendercurrentnodeaslink="false" hideinteriorrootnodes="true"></asp:sitemappath>
```

#### * Add the following code in the `$(document).ready(function ()` of this page
```
$(".container-fluid > span:first-child").css("visibility", "visible");
```

## 3. For other layout pages (LTLanding02.aspx , LTPage03.aspx, LTLandingPageLayout.aspx)
#### * Check if the following line of code is exist under the `<div class="container-fluid">`
```
<asp:sitemappath runat="server" sitemapproviders="SPSiteMapProvider,SPXmlContentMapProvider" rendercurrentnodeaslink="false" hideinteriorrootnodes="true"></asp:sitemappath>

```
If it is there, make sure the `rendercurrentnodeaslink` is set to false.
If it is missing, add the code.

## 4. Modify Processs.js
Append the following method at the end of Processes.js
```
$(function () {
	if($('#breadcrumbForPages').length > 0){
				
		$("#breadcrumbForPages > span:nth-child(1) > span:last").replaceWith(function() {
   			 var text = $.trim($(this).text());
   			 
    		return '<span><a id="currentPageA" href="' + _spPageContextInfo.webServerRelativeUrl+ '">' + text + '</a></span>';
		});
		
		$("#currentPageA").css('font-family',"'open_sansregular', sans-serif");
		$("#currentPageA").css('font-size',"16px");
		$("#currentPageA").css('color',"#438FBE");
		$("#currentPageA").css('margin',"margin");
		
		$("#breadcrumbForPages > span:first-child").append("<span> > </span> <span id='currentPageSpan'>Process Recipes</span>");
		$("#currentPageSpan").css('font-family',"'open_sansregular', sans-serif");
		$("#currentPageSpan").css('font-size',"16px");
		$("#currentPageSpan").css('margin',"margin");
				
		}
		
		
})		

```

## 5. Modify the lt_cpCore.js
Replace the `breadcrumbLoadedSuccess` method in the script
```
breadcrumbLoadedSuccess: function (term, listItem) {
		var nodeTree = LTCore.findNodeTree(term);

		if (nodeTree != null) {
			var rootItem = $(".navigationTop--nav__items .navigationTop__item > a[href='" + nodeTree.Url + "']")[0];
			if (rootItem == null) {
				nodeTree.Url = nodeTree.Url.substring(0, nodeTree.Url.length - 1);
				var rootItem = $(".navigationTop--nav__items .navigationTop__item > a[href='" + nodeTree.Url + "']")[0];
			}
			if (rootItem != null) {
				$(rootItem).parent().addClass("active");
			}
			var breadcrumbs = jQuery(".container-fluid > span");
			var html = "";
			html += "<span><a href='" + _spPageContextInfo.siteServerRelativeUrl + "'>" + LTCore.siteTitle + "</a><span> > </span></span>";
	
			if(nodeTree.Child == null){
				html += "<span>" + nodeTree.Name + "</span>";
			}
			
			else if (nodeTree.Child != null) {
			
				html += "<span><a href='" + nodeTree.Url + "'>" + nodeTree.Name + "</a></span>";
			
				if(nodeTree.Child.Child == null && (typeof (_spFriendlyUrlPageContextInfo) != "undefined") && (nodeTree.Id == _spFriendlyUrlPageContextInfo.termId || listItem == null)){
				html += "<span> > </span><span>"+ nodeTree.Child.Name+"</span>";
				}
				else{
				html += "<span> > </span><span><a href='" + nodeTree.Child.Url + "'>" + nodeTree.Child.Name + "</a></span>";
				}
			}
			if (nodeTree.Child != null && nodeTree.Child.Child != null) {
				if(nodeTree.Child.Child.Child == null && (typeof (_spFriendlyUrlPageContextInfo) != "undefined") && (nodeTree.Id == _spFriendlyUrlPageContextInfo.termId || listItem == null)){
				html += "<span> > </span><span>"+ nodeTree.Child.Child.Name+"</span>";
				}
				else{
				html += "<span> > </span><span><a href='" + nodeTree.Child.Child.Url + "'>" + nodeTree.Child.Child.Name + "</a></span>";

				}
			}

			if (typeof (isSimpleLinkHeader) == "undefined") {
				if (typeof (_spFriendlyUrlPageContextInfo) == "undefined") {
					// page (no friendly name)
					html += "<span> > </span><span>" + listItem.get_item("Title") + "</span>";
				} else if (nodeTree.Id != _spFriendlyUrlPageContextInfo.termId && listItem != null) {
					// page (friendly name)
					html += "<span> > </span><span>" + listItem.get_item("Title") + "</span>";
				}
			}

			breadcrumbs.html(html);
			$(".container-fluid > span:first-child").css("visibility", "visible");

		}
	},
```

## 6. Code for insert element in breadcrumb
Please put the following code in a script that will run when the page for showing items in a process recipes is loaded.
```
var linkToProcessesPage = _spPageContextInfo.webServerRelativeUrl + '/Processes.aspx';
$("<span><a href='"+linkToProcessesPage +"'>Process Recipes</a></span><span> > </span> ").insertBefore($("#breadcrumbForPages > span:nth-child(1) > span:last"));
```
