## Bar Charts over Pie or Bubble Charts for accurate comparisons
William Cleveland and Robert McGill were one of the first researchers to provide scientific results to back up what had been mostly common sense arguments and critiques of existing charts. In their landmark 1984 study of graphical perception, Cleveland and McGill ordered graph types according to how accurately people were able to "decode" the data from visual properties (for example, the area of a circle, the angle of lines, or the length of bars). A simplified version of their resulting hierarchy of graphical encodings is as follows, from most accurate to least:

1. position (dot plots, scatter plots)
2. length (bar and column charts)
3. angle (pie charts)
4. area (bubble charts)
5. color (choropleth maps)

## Use Scatterplots not Parallel Coordinate Charts
Matthew Kay and Jeffrey Heer, from the University of Washington Interactive Data Lab, looked at the data behind a study by Lane Harrison et al. in 2014 that ranked the effectiveness of visualization types, and emerged with a refined punch line.

When it comes to choosing a plot type that allows the reader to make the most accurate determination of the relationship between two variables, Kay and Heer suggest that scatterplots are your best bet, not parallel coordinate charts. 

- source: https://blogs.scientificamerican.com/sa-visual/the-science-of-visualization/


## Use Small Multiples: spatial comparisons >> temporal comparisons (eyes beat memory)
Tamara Munzer, a professor of computer science at the University of British Columbia, advises designers to help readers make comparisons as easily as possible. This means putting the things to be compared side-by-side (spatially) rather than in sequence (temporally). In her words, "eyes beat memory" since our brain is much better at looking at two items to compare than it is at remembering two items that were shown one after the other, as in an animation or video. She's not the first to advocate spatial comparisons, but it's good advice for any data visualization. What does it mean in practical terms? To show change, don't assume an animation is the answer. Reveal change or difference by presenting each stage right next to each other. Your end result is a grid of charts that Edward Tufte calls "small multiples."

- source: https://www.poynter.org/news/6-lessons-academic-research-tells-us-about-making-data-visualizations

### Chart Size: bigger isn't better for reader comprehension
Researchers studying the effect of size found that, as charts become shorter, reader accuracy decreases. However, while making charts taller increases accuracy, the effect quickly plateaus. The studies suggest that there is an optimal chart size that maximizes accuracy, which designers must consider along with the layout of any given page. Big charts may have more visual impact, but there is no added value in terms of reader comprehension.