Emitters emit signals to receivers.

`EmitterMixin` gets the backend from the experiment and wraps the `emit` call with whatever's appropriate for the backend. It also has to wrap `connect`.