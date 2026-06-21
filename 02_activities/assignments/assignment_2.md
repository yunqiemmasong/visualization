# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
    Good Visualization reference: https://public.tableau.com/app/profile/wi.first.detector.network/viz/InvasiveSpeciesCalendar/WisconsinInvasiveSpeciesCalendar; First, it has a clear audience and purpose: helping users identify which invasive species to look for during different times of the year, based on life stage and detectability. This makes the visualization task-oriented rather than decorative, which aligns with the principle that good visualizations should support a specific analytical or practical goal. Second, the calendar structure is appropriate for the data because the main variable is seasonal timing. Organizing species by month makes the temporal pattern easy to interpret without requiring the user to read a long table. This supports Cleveland and McGill’s idea that effective visualizations use visual encodings that make comparisons easier for the viewer.Third, the visualization is interactive, which improves usability. Users can explore the overview first, then filter or inspect details about particular species, matching Shneiderman’s “overview first, zoom and filter, then details-on-demand” principle. This is especially useful because invasive species data can be complex and overwhelming if presented all at once. Finally, the visualization likely reduces cognitive load by combining timing, species, and detectability into one organized view. According to Munzner’s visualization framework, a good visualization should match the data, the user’s task, and the available visual encoding. This calendar does that well because it turns a complex ecological monitoring problem into an accessible seasonal reference tool. 

    Bad Visualization reference: https://public.tableau.com/app/profile/darya2062/viz/Session44/Dashboard1
    I would classify this Tableau dashboard as a bad visualization because it does not communicate its message clearly or efficiently. First, the dashboard lacks a strong visual hierarchy: multiple elements compete for attention, making it difficult to know where to look first. According to Munzner, effective visualization should align the design with the user’s task; when the main takeaway is unclear, the visualization fails to support interpretation. Second, the dashboard appears visually cluttered. Too many charts, colours, labels, or dashboard components can increase cognitive load and make it harder for viewers to identify meaningful patterns. This violates the principle that visualizations should reduce complexity rather than add to it. Third, the design does not sufficiently guide comparison. Cleveland and McGill argue that people interpret values most accurately when data are encoded using position along a common scale. If the dashboard relies heavily on colours, shapes, or crowded visual elements instead of clear axes and aligned comparisons, it becomes harder for users to make accurate judgments.

    Citations: University of Wisconsin–Madison Extension. (n.d.). Wisconsin Invasive Species Calendar. Wisconsin First Detector Network. Retrieved June 12, 2026, from https://fyi.extension.wisc.edu/wifdn/tools/wisconsin-invasive-species-calendar/

    Wisconsin First Detector Network. (2021). Wisconsin Invasive Species Calendar [Tableau visualization]. Tableau Public. https://public.tableau.com/app/profile/wi.first.detector.network/viz/InvasiveSpeciesCalendar/WisconsinInvasiveSpeciesCalendar

    Shneiderman, B. (1996). The eyes have it: A task by data type taxonomy for information visualizations. Proceedings of the 1996 IEEE Symposium on Visual Languages, 336–343. https://doi.org/10.1109/VL.1996.545307

    Cleveland, W. S., & McGill, R. (1984). Graphical perception: Theory, experimentation, and application to the development of graphical methods. Journal of the American Statistical Association, 79(387), 531–554. https://doi.org/10.1080/01621459.1984.10478080

    Munzner, T. (2014). Visualization analysis and design (1st ed.). A K Peters/CRC Press. https://doi.org/10.1201/b17511
      ```
    - How could this data visualization have been improved?  
      ```
    For the good visualization (invasive species): the tool could include stronger filtering and search options. Because invasive species calendars can contain many species, users may want to filter by plant, insect, disease, habitat, region, or management priority. This would better support Shneiderman’s principle of “overview first, zoom and filter, then details-on-demand,” because users could begin with the full calendar and then narrow it to the species most relevant to them. The visualization could also make uncertainty or regional variation more explicit. Species detectability may vary by local climate, geography, or year-to-year seasonal differences. Showing whether dates are approximate, region-specific, or based on average conditions would help users avoid interpreting the calendar as exact. This would improve transparency and prevent overconfidence.

    For the bad visualization (Paris Subway): I would improve it by first simplifying the dashboard and focusing on one clear analytical question. Unnecessary charts, decorative elements, and repeated information should be removed. Second, the charts should use clearer titles, axis labels, legends, and annotations so the viewer understands what is being measured and why it matters. Third, the dashboard should use colour more intentionally: colour should highlight important categories or trends, not decorate the page. Finally, interactivity should be improved through useful filters or drill-down options. This would better follow Shneiderman’s principle of “overview first, zoom and filter, then details-on-demand.” Overall, the visualization would be stronger if it were cleaner, more focused, easier to compare, and more directly connected to the viewer’s task.






      
      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-09`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [1] Create a branch called `assignment-2`.
- [1] Ensure that the repository is public.
- [1] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [1] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
