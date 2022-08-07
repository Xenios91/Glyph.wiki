## How to use Glyph

### Creating a model

1. On the home page to start a user should select "Click here to start" or the user can select the navbar link at the top called "Upload".
2. Once a user is presented with the upload screen, a user can upload any ELF 32/64 bit binary shared object or executable to have analysis performed. When uploading this binary, if it is the first model being generated it will be required to be a model, as we need one to make predictions on.
3. A model name will be required, this is just a reference to that machine learning model that is being generated so it can be used to run predictions against it.
4. Next there is a drop down select field that currently only holds one type "Multi Class". This is the only current available type of classification available.
5. Upon filling out the required fields a user can then upload their binary by selecting "Select your file". Upon a selection the binary will be uploaded and a model will be created. Note - Depending on the binary size, this may take a while. A status is available on the "View Models" page within the navbar.

### Creating a prediction

1. On the home page to start a user should select "Click here to start" or the user can select the navbar link at the top called "Upload".
2. Once a user is presented with the upload screen, a user can upload any ELF 32/64 bit binary shared object or executable to have analysis performed. When uploading this binary, if it is the first model being generated it will be required to be a model, as we need one to make predictions on. If you have not completed this step, please see "Creating a model" above.
3. The user will then need to uncheck the "Generate Model" box as we are not creating a model.
4. A task name will then be required for predictions. A task name is simply a reference to the predictions made so they can be looked up once completed.
5. A model will be required to be selected, in the "Select Model" drop down, a user will need to select the previously generated model to use for predictions to be made against.
6. Within the "Select ML Class Type" drop down, a user currently will just leave it "Multi Class", as this is the only type currently supported.
7. Finally, a user can select "Select your file" to select a binary shared object or executable to be uploaded. Note - Depending on the binary size, this may take a while. A status is available on the "View Predictions" page within the navbar.

### Evaluating the prediction vs the model