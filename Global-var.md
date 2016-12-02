```
<@IF:[!$_SERVER['REQUEST_TIME']:dateFormat(H):lt(12)!]>
    Morning
<@ELSEIF:[!$_SERVER['REQUEST_TIME']:dateFormat(H):lt(16)!]>
    Day time
<@ELSEIF:[!$_SERVER['REQUEST_TIME']:dateFormat(H):lt(19)!]>
    Evening
<@ELSE>
    Night
<@ENDIF>
```

$_GET, $_POST, $_SESSION

Someone please name this function