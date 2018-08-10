**From July 2018**
1) Since the toronto_books dataset had around 37 million queries and based on data_helpers.py we couldn't save the whole queries' ids in one .id file (memory crashed), therefore we had to change the data_helpers.py code in order to separate .ids file into many chunks and also read from all these files to load them in a list.

2) There was not any code related to validating during training process, therefore we added the valid_step method in to unreferenced_metric.py file and called it after every training step.

**To Do List:** 
1) Train the unreferenced_metric model for toronto_books dataset.
2) Use the trained model to predict the unreference_metric for generated replies of LarryKing dataset (based on seq2seq model) and their queries.
3) Find the Ruber metric's score for all the generated replies of LarryKing dataset with different temperatures that have been used for softmax function in seq2seq model.