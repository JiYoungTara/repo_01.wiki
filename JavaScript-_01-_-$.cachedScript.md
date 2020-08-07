- $.getScript().done(function(){}).fail(function(){});



- 캐시 된 스크립트를 가져올 수 있는 $.cachedScript() 
```
$.cachedScript  = function(url, option){
    option = $.extend(option || {}, {
        dataType : "script",
        cache : true,
        url : url 
     });
   return $.ajax(options);
}

$.cachedScript('ajax/test.js').done(function(script, textStatus){
     console.log(textStatus)
}

```