This is just a page to list some ideas for documentation once things mature a bit.

## Top-down and bottom-up docs

I (Kenny) think it'd be cool to have an introduction page in the user guide that explains things in a top-down way, like:

```
experiment (top)
   |
    stream
       |
        task
           |
            block (bottom)
```

Each layer gets a few sentences, ordered from top to bottom. This will cause a natural narrative flow since, in order to explain a layer, you naturally start to refer to the next layer. This is a good way to provide a very brief overview of how things are structured.

However, in learning to write AxoPy experiments, it makes sense to start by introducing messaging, then blocks (which make use of messaging), then talk about hooking up blocks in a task, etc.

By the way, this was inspired by [SQLAlchemy is like an onion](https://youtu.be/woKYyhLCcnU?t=708). The idea then is to show the onion, then explain each layer from the inside out.