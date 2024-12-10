# Front end

## SSP 

### Template variables

Use the following variable template style in SSP body:

```javascript
${person.persistedId}"
```

BUT the following style in inline JavaScript (to avoid confusion):

```velocity
<%= person.persistedId %>
```

### SSP Scala imports

```velocity
<% import software.altitude.core.models.Person %>
```

### Template parameters

```velocity
<%@ val title: String %>
```

### "if"

```velocity
#if (condition)
    My HTML
#end
```

### "for"

```velocity
 #for (person <- people)
    <div>${person.name}</div>
 #end
```
