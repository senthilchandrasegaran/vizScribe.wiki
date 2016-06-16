Adding new timeline visualizations are more involved than editing
existing timeline visualizations.
This is because it entails the following:
  1. Adding a new upload field in the `upload data` form.
  2. Editing the code at the server to add this new dataset.
  3. Adding a handler to send the code to the client
  4. Adding a function at the client-side code to visualize and interact
     with this code.

Before we get into details, let us take a look at the code organization:

![code organization]()


