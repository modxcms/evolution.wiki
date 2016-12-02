```
<@IF:[*template:is(0)*] >
    Template is blank
<@ELSE>
    Template is [*template:templatename*]
    <@IF:[*description:isNotEmpty*]>
        [*description*]
    <@ENDIF>
<@ENDIF>
```

or

```
<!--@IF:[*template:is(0)*] -->
    Template is blank
<!--@ELSE-->
    Template is [*template:templatename*]
    <!--@IF:[*description:isNotEmpty*]-->
        [*description*]
    <!--@ENDIF-->
<!--@ENDIF-->
```
(For html editor)