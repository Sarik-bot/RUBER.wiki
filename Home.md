**From July 2018**
1) Since the toronto_books dataset had around 37 million queries and based on data_helpers.py we couldn't save the whole queries' ids in one .id file (memory crashed), therefore we had to change the data_helpers.py code in order to separate .ids file into many chunks and also read from all these files to load them in a list.

2) There was not any code related to validating during training process, therefore we added the valid_step method in to unreferenced_metric.py file and called it after every training step.

**August 12 2018**
1) Train unreferenced_metric model for 3 million queries of toronto_books dataset.
2) Split Larry king dataset into two part:
 a) train seq2seq model on first part and generate responses for them.
 b) train unreferenced metric model for second part.
3) Find the Ruber metric's score for all the generated replies of second part of LarryKing dataset with different temperatures for model trained from 3 million toronto_books dataset.
4) Find the Ruber metric's score for all the generated replies of second part of LarryKing dataset with different temperatures for model trained from second part of Larry King dataset.

**issue 3 and 4):** when try to predict the unreferenced score for test set gives this error:
Number of ways to split should evenly divide the split dimension, but got split_dim 0 (size = 1) and num_split 2
at Line 145 of unreferenced_metric.py file.
