Emitters emit signals to receivers.

Both emitters and receivers can be added to a `Block`, `Task`, or `Stream` by just decorating methods with `@emitter` or `@receiver`.

```python
class CustomBlock(Block):
    """Block that receives and emits some things."""

    @receiver
    def data_receiver(self):
        out = 2 * data + 3
        self.data_emitter(out)

    @emitter
    def data_emitter(self):
        """
        An emitter implementation just returns the data to be emitted.
        The `@emitter` decorator ensures through the messaging backend
        that receivers get this data.
        """
        return data
```

`StorageStream` is special in that when an emitter is connected to it, it should be able to hook into this event to set up a table for storage with the names of the items (and potentially their datatype).