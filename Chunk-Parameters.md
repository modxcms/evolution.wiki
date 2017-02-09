Chunk-calls can handle custom placeholders. This allows for example to use chunks in row-templates of snippets like Wayfinder or a Ditto-listing, to replace custom placeholders inside of chunks.

### Chunk "chunkName"
    <div>
      <h3>[+title+]</h3>
      <p>[+body+]</p>
    </div>

### Calling {{chunkName}}
    {{chunkName?title='First post'&body='Hello World!'}}

### Other Examples
    {{buttons?
      &pagetitle='[+pagetitle+]'
      &id='[+id+]'
      &url='[~[+id+]~]'
    }}
  
  
  
#### References
- https://github.com/modxcms/evolution/issues/625