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

It is useful for creating pages with complicated structure such as management screen. Previously, when such a branching process was necessary, it was necessary to create many chunks.