Here is the flow of the Pekko-powered import pipeline:


```
     Source
       |
       v
  Assign UUID
       |
       |---------------------------------------------------
       |                   |               |              |
       v                   v               v              v
 Extract Metadata     File Store     Update Stats     Add Preview
       |
       v
  Persist Asset
       |
       v
    Index Asset
       |
       v
 Facial Recognition
       |
       v
     Sink
```

