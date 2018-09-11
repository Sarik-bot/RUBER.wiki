**From July 2018** Done
1) Since the toronto_books dataset had around 37 million queries and based on data_helpers.py we couldn't save the whole queries' ids in one .id file (memory crashed), therefore we had to change the data_helpers.py code in order to separate .ids file into many chunks and also read from all these files to load them in a list.

2) There was not any code related to validating during training process, therefore we added the valid_step method in to unreferenced_metric.py file and called it after every training step.

**August 12 2018** Done
1) Train unreferenced_metric model for 3 million queries of toronto_books dataset.
2) Split Larry king dataset into two part:
 a) train seq2seq model on first part and generate responses for them.
 b) train unreferenced metric model for second part.
3) Find the Ruber metric's score for all the generated replies of second part of LarryKing dataset with different temperatures for model trained from 3 million toronto_books dataset.
4) Find the Ruber metric's score for all the generated replies of second part of LarryKing dataset with different temperatures for model trained from second part of Larry King dataset.


**August 27 2018**
1) Ruber metrics results for LK_part1 generated responses. (There wasn't any pattern in the Ruber metric value for generated response by increasing the temperature value)

**Todo List:**
1) Compute Ruber metric value of responses generated for whole LK dataset. (unref model trained on 3m toronto_books)
2) Compare the output with the Ruber metric value of responses generated for LK_part1

**September 10 2018**

By comparing the Ruber metric of responses generated for LK_part1 and whole LK dataset, the Ruber metric for whole LK responses with various temperatures are higher than LK_part1 responses.
Number of trained queries for LK_part1 is 115k
Number of trained queries for whole LK is 253k

**Todo List:**
1) Train the unreferenced model of Ruber metric for more epochs, in order to be sure that the whole data has been trained (since in each train_step we are randomly sample from queries/replies). Then, check if it is convergence or not.
2) Sample some generated sentences from LK dataset (for each temperature) and rate them according to various aspects like grammatically, semantically, syntactically with ranges from 1-5 and then compare their human annotated scores with the Ruber metric values.
 