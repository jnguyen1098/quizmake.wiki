To stop using preview mode and actually export your questions to Moodle, use `--export-gift FILENAME` in addition to your usual command in order to create a GIFT file. Before using the GIFT file, it is important to note the caveats:

Categories aren't built into quizmake just yet (but will be in a future update). If your folder had 10 debugging questions, 10 trivia questions, and 10 design patterns questions, you'd want each student to have 3 questions each: 1 from debugging, 1 from trivia, and 1 from design patterns. 

The issue is that if you upload all questions to the same bank, some students might get 3 debugging questions or 2 trivia questions and 1 design pattern question. There is a workaround, but it is somewhat annoying. You basically create a "category" for every question archetype. For example, creating a "category" for debugging, importing your 10 debugging questions, then creating a "trivia" category and importing your 10 trivia questions, and so on.

You can see the categories in every Moodle testing assessment: 

![](https://i.imgur.com/FKBVg8A.png)

As you can see, there is a default. We can leave that.

You can add more categories by scrolling to the bottom. Make sure when creating a category, you choose the appropriate top-level:

![](https://i.imgur.com/WWXq3ds.png)

You'll want to create one for every question:

![](https://i.imgur.com/bXC1GPZ.png)

Then when you want to import your questions, you'd go to the import prompt and pick 'GIFT':

![](https://i.imgur.com/8d7Co79.png)

...and then upload the file.

![](https://i.imgur.com/Gg6sHBA.png)

Go to the question section, painstakingly select every question you've created for a single category, and then choose [MOVE TO>>>]:

![](https://i.imgur.com/GDH6ZdW.png)

Due to time constraints, this and other features were not implemented. They will be, though.