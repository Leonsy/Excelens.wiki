## Changes in customSystem.html
### 1. Add the code to show breadcrumb in customSystem.html
```
<span id="breadcrumbForPages" class="ms-dialogHidden">`
<!--MS:<asp:SiteMapPath runat="server" SiteMapProviders="" SiteMapProvider="SPContentMapProvider" RenderCurrentNodeAsLink="false" NodeStyle-CssClass="breadcrumbNode" CurrentNodeStyle-CssClass="breadcrumbCurrentNode" RootNodeStyle-CssClass="breadcrumbRootNode" HideInteriorRootNodes="true" SkipLinkText=""/>-->
</span>
```
Add the code as follows
![](https://s12.postimg.org/lzc09du5p/Capture1.png)

### 2. Change the contentRow padding to 0px
![](https://s15.postimg.org/64baewxx7/Capture2.png)


## Changes in LTTeamHomePageLayout.aspx
### 1. Add or replace the following code under  `<div class="container-fluid">`
```
<asp:sitemappath runat="server" sitemapproviders="SPSiteMapProvider,SPXmlContentMapProvider" rendercurrentnodeaslink="false" hideinteriorrootnodes="true"></asp:sitemappath>
```

### 2. Add the following code in the `$(document).ready(function ()` of this page
```
$(".container-fluid > span:first-child").css("visibility", "visible");
```

