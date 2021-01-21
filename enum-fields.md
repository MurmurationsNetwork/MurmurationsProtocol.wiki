There are three things related to enums that aren't well specified in JSON schema, which we need to figure out how to handle well:

- labels for enums
- multi-select enums
- enum-like fields that allow adding a user-defined value, to be used in UIs as autocomplete nudges e.g. "other (please specify)",  select options, etc.

The first two are fairly critical.
The last one we haven't immediately run into the requirement for, but we probably will, given the context of flexible interoperability we're designing for. 

Desirable features probably include: 

 - Concise and intuitive syntax
 - Graceful degradation in existing UIs
 - No schema preprocessing required to use existing validators

We've done some tinkering to find ways to handle these features in a way that doesn't break JSON Schema, is intuitive to use, and works with JSON Forms.

There are a whole bunch of different ways this can be done, and lots of examples from various form projects. We might want to do a fuller survey, but to start here are a few options that look most promising from experiments so far: 

**For a strict, single-value enum with labels:**

`   "enumField": {`
      `"type": "string",`
      `"enum" : ["foo","bar","baz"],`
      `"labels" : {`
        `"foo" : "This is foo",`
        `"bar" : "This is bar",`
        `"baz" : "This is baz"`
      `}`
    `}`

Features: 
 - Degrades gracefully to value input (no label) in existing UIs
 - Concise and readable
 - Validates 

**For a strict enum that accepts multiple values**

`    "multiEnumField":{`
      `"type": "array",`
      `"items": {`
         `"type": "string",`
         `"enum": [`
             `"foo",`
             `"bar",`
             `"baz"`
          `],`
         `"labels":{`
           `"foo" : "Fooish",`
           `"bar" : "Baresque",`
           `"baz" : "Bazian",`
        `}              `
      `}`
    `}`
  
Features: 
 - Degrades relatively gracefully to array input (no label) in existing UIs
 - Relatively concise and readable
 - Clear semantic and structural relationship to single enum
 - Validates

This basic approach of adding a separate object for labels has the advantage of keeping annotative content at least somewhat separate from the validation content. 