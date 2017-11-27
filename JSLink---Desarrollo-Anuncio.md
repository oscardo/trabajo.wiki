(function () {

var itemCtx = {};
itemCtx.Templates = {};

itemCtx.Templates.Header = "<table>";
itemCtx.Templates.Item = ItemOverrideFun;
itemCtx.Templates.Footer = "</table>";

itemCtx.BaseViewID = 1;
itemCtx.ListTemplateType = 103;

SPClientTemplates.TemplateManager.RegisterTemplateOverrides(itemCtx);

})();

function ItemOverrideFun(ctx) {

var _comentario = ctx.CurrentItem.Comments;
var _url = ctx.CurrentItem.URL;
var _valor_textual = ctx.CurrentItem.Valor_x0020_textual;
	//font-color: C5202C; //color ofcial
	var src = '';
	src = src + '<p style="text-align:center; font-size: 20px; text-transform: uppercase; "><font color="#C5202C"><B><i>'+ _valor_textual + '</i></B></font></p>';
	src = src + '<div>';
	src = src + '<hr>';
	src = src + '<a href="'+ _url +'" target="_blank">';
	src = src + '<p style="text-align:center;"><b><font color="black">' + _comentario + '</font></b></p>';
	src = src + '</a>';
	src = src + '<hr>';
	src = src + '</div>';
    return src;
 
return src; //"<tr><td style='vertical-align:top'>" + "<div class='dateBox'><div class='dayDateBox'>" + d.getDay() + "</div><div class='monthDateBox' >" +  monthNames[d.getMonth()] + "</div></div>"+ "</td><td><b>" + _announcementTitle + "</b>" + _announcementDesc +"<a href='/Lists/Announcements/DispForm.aspx?ID='"+ _announcementID + "'> Read Moreâ€¦</a><p></p></td></tr>";
}