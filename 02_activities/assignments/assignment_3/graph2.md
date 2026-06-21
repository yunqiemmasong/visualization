# Data Visualization

## Assignment 3:Graph 2
    > What software did you use to create your data visualization?
    I used R in a Jupyter Notebook to create this data visualization. The main plotting software was ggplot2, with supporting packages from the tidyverse, including dplyr, forcats, and lubridate. I also used the viridis package for the colour palette and repr to adjust the plot display size.

    > Who is your intended audience? 
    Goverment workers, public health scientists, and anyone who would like to know the vaccine states of people living in Canada.

    > What information or message are you trying to convey with your visualization? 
    The intended audience is students, instructors, and public-health-data readers who want to compare COVID-19 case patterns across selected Ontario Public Health Units. The graph is also understandable to a broader public audience, but it is most useful for people already familiar with public health surveillance data and monthly case comparisons.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    The visualization shows how new COVID-19 cases changed by month across selected Ontario Public Health Units, including Hamilton, Simcoe Muskoka, Waterloo, and Halton, from February 2022 to February 2023. The main message is that the burden of new cases varied both by month and by public health unit. The circular layout emphasizes the cyclical passage of months and makes it possible to compare the four PHUs within each month.

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    I ensured reproducibility by using R code to import the data, load the required packages, filter the date range, define the variables used in the plot, set the colour scale, and generate the final graph. Because every step is written in code, another person can rerun the notebook using the same data files and produce the same visualization. Since R and ggplot2 are reproducible tools, the plot is not dependent on manual editing. If a non-reproducible tool were used instead, it would be harder to check the data processing steps, update the plot with new data, or verify whether the final visualization accurately reflects the original dataset.

    > How did you ensure that your data visualization is accessible?  
    I used a clear title, axis labels, and a legend so readers can understand what the colours and values represent. I also used the viridis colour palette, which is designed to be more readable for people with common forms of colour vision deficiency. The large plot size and larger text improve readability. However, because circular barplots can make exact comparisons harder than standard barplots, I would also provide the underlying data table or a written caption explaining the main pattern for readers who may have difficulty interpreting the radial layout.

    > Who are the individuals and communities who might be impacted by your visualization?  
    The visualization may impact people living in the selected Ontario Public Health Units, including Hamilton, Simcoe Muskoka, Waterloo, and Halton. It may also affect public health workers, healthcare planners, local governments, researchers, students, and community members who use COVID-19 data to understand local disease patterns. The visualization could shape how people perceive relative COVID-19 burden across regions, so it should be interpreted carefully to avoid stigmatizing communities or making unsupported conclusions about why case counts differ.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    I included the features needed to compare COVID-19 cases across place and time: date, public_health_unit, and new_cases. I focused on the selected PHUs used for the circular barplot and filtered the data to the relevant time range, February 2022 to February 2023. I excluded variables that were not needed for this specific message, such as age group, sex, vaccination status, hospitalization, and other public health units. This helped keep the visualization focused on monthly new case patterns across the selected regions rather than trying to show too many variables at once.

    > What ‘underwater labour’ contributed to your final data visualization product?
    Public health workers, laboratories, testing centres, hospitals, and government agencies collected, reported, cleaned, and maintained the COVID-19 case data before it could be used in the assignment. Course instructors and data maintainers prepared the assignment files and formatted the datasets for analysis. Software developers also contributed by creating and maintaining R, Jupyter Notebook, ggplot2, tidyverse, viridis, and other packages used to make the plot. My own work also included importing the data, checking variable types, filtering the dataset, adjusting plot settings, choosing the visual design, and testing the code until the graph matched the intended output.


### Code

library(tidyverse)
library(repr)
library(viridis)
library(ggridges)
library(GGally)
library(ggbeeswarm)
library(zoo)
library(lubridate)

covid_phu.df <- read_tsv(
  "./Ontario_daily_change_in_cases_by_phu_long.tsv",
  col_types = "Dfdd"
)

circular_barplot.df <- covid_phu.df %>%
  filter(public_health_unit %in% c("Hamilton", "Simcoe Muskoka", "Waterloo", "Halton"))

options(repr.plot.width = 20, repr.plot.height = 20)

circular_barplot_tidy.df %>%
  filter(date >= ymd("2022-02-01"),
         date <= ymd("2023-02-28")) %>%
  ggplot(aes(x = floor_date(date, unit = "month"),
             y = new_cases,
             fill = fct_reorder(public_health_unit, new_cases, .desc = TRUE))) +
  geom_col(position = "dodge") +
  theme_bw() +
  theme(text = element_text(size = 20)) +
  guides(fill = guide_legend(title = "Public Health Unit")) +
  ylim(-50, 300) +
  xlab("Date") +
  ylab("New monthly Cases") +
  ggtitle("New cases per month across Ontario Public Health Units") +
  scale_x_date(date_breaks = "1 month",
               date_labels = "%b-%Y",
               expand = c(0, 2)) +
  scale_fill_viridis_d() +
  coord_polar(start = 0)

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-16`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * Two distinct data visualizations (for example, PNGs, PDFs, or screenshots)
        * Two Markdown files answering all questions for each visualization (including a link to your dataset in both files)
        * One Python file contains the complete code and visualization, and another file (with or without code) contains the visualization.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [1] Create a branch called `assignment-3`.
- [1] Ensure that the repository is public.
- [1] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [1] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
