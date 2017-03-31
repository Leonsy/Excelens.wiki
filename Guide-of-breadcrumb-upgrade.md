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
		//$("#currentPageSpan").css('color',"#438FBE");
		$("#currentPageSpan").css('margin',"margin");
		
		//For testing
		//var linkToProcessesPage = _spPageContextInfo.webServerRelativeUrl + '/Processes.aspx';
		//$("<span><a href='"+linkToProcessesPage +"'>Process Recipes</a></span><span> > </span> ").insertBefore($("#breadcrumbForPages > span:nth-child(1) > span:last"));

		
		}
		
		
})		

```



