https://github.com/modxcms/evolution/blob/v1.2/manager/media/style/MODxRE2/welcome.tpl#L58

https://github.com/modxcms/evolution/blob/v1.2/manager/actions/welcome.static.php#L262-L263

```
<i class="[&icons_security_large&]" alt="[%user_management_title%]"> </i>
```
```
$welcome_tpl = $modx->parseText($welcome_tpl,$_lang, '[%','%]');
$welcome_tpl = $modx->parseText($welcome_tpl,$_style,'[&','&]');
```