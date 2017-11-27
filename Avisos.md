(function () {
    var overrideCtx = {};
    overrideCtx.Templates = {};    
    overrideCtx.Templates.Header ='<ul class="Aviso">';
	overrideCtx.Templates.Item = renderItem;
	overrideCtx.Templates.Footer = '</ul>';
	overrideCtx.BaseViewID = 1;
	overrideCtx.ListTemplateType = 100;
 
    SPClientTemplates.TemplateManager.RegisterTemplateOverrides(overrideCtx);
})();

function renderItem(ctx) {
	var fecha = ctx.CurrentItem.Fecha;
	var descripcion = ctx.CurrentItem.Descripcion;
	var titulo = ctx.CurrentItem.Title;

	var src = '<li>';	
	src = src + '<div>';
	src = src + '	<span class="date">'+  fecha +'</span>';
	src = src + '	<p class="texto">';
	src = src + '		<span>'+ titulo +'</span>';
	src = src + descripcion;
	src = src + '	</p>';
	src = src + '</div>';
	src = src + '</li>';
	
    return src;
}

ruta de conexion: ~sitecollection/Style Library/XXX/jslink/anuncio.js
