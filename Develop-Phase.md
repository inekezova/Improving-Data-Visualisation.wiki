![image](https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/954a5e66-0292-4da2-b539-c372b6e181f1)

## Concepting 
As part of the development process, I structured the product into distinct levels, refining the concept through several meetings with my mentors. One significant enhancement was the creation of a multi-level portal, which allowed for a more nuanced user experience. Additionally, I integrated features for projecting both employee impact and project impact over time, leveraging AI capabilities for accurate estimations. In a meeting with my design mentor from Bankai, Wietse, he suggested adding the projections for a complete picture and provided a Figma prototype demonstrating how they use projections in their company.

The concept involved developing a web portal with four interactive levels of
data visualisation:

- Level 1- Departments Overview: A flowchart showing the departments of a company and their relationships. Hovering over a department displays its connections to other departments and its top four dependencies as KPIs.
- Level 2 - Department Processes: Clicking on a department (e.g., Marketing) reveals the processes within that department and their connections to the main departments. This level includes visualised flows and detailed KPIs for each process.
- Level 3 – Process Analytics Dashboard: A detailed dashboard with graphs tracking metrics over time for the selected department process.
- Level 4 – Advanced Analytics: In-depth information on specific metrics, including projections and impact assessments. 


## User Journey Flow
During the Develop phase, I consulted with Thijn, the senior UX/UI designer from Bankai. Thijn suggested creating a user flow to outline how users would navigate through the product. This step was crucial for establishing a clear and efficient user experience. Following Thijn's advice, I developed the main user flow, ensuring a logical progression through the product.

![image](https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/6c2447d9-9a82-4000-b9fe-e7cfc847c9c6)

## Understanding Marketing & Communication department processes/ Interview with Jos Cup

I needed to downdrill into a specific department, so I selected Marketing & Communication and conducted a crucial interview with my mentor at Tada, which was crucial for understanding how the marketing department operates. This interview provided valuable insights into the processes, objectives, and challenges faced by the marketing department within a company. By delving into topics such as strategy development, collaboration with other departments, performance metrics, and common challenges, I gained a deeper understanding of the intricacies involved in marketing operations.

Main points discussed:

- Jos outlined the primary objectives of marketing departments, such as lead generation and communication, and explained the typical process flow involved in developing marketing strategies. 

- Additionally, he shed light on the collaboration between marketing and other departments, particularly sales, emphasising the importance of aligning efforts to achieve common goals. 

- Furthermore, Jos discussed the metrics and key performance indicators (KPIs) used to evaluate the success of marketing efforts, highlighting the significance of tracking metrics across the customer journey. He also addressed common challenges faced by marketing departments, particularly regarding data management and conversion optimisation.

[Full Interview Transctript](https://github.com/user-attachments/files/15968607/Marketing.Department.Processes.Interview.Transcript.pdf)

Overall, the interview with Jos Cup from Tada provided valuable insights that informed the development of the app/web portal, especially concerning the down-drilling into the marketing department processes. By leveraging this understanding, I was able to design features and functionalities that cater to the specific needs and challenges of marketing professionals within organisations.

## Style Guide
Next, I focused on establishing a cohesive visual identity for the product. I began by crafting a color palette and style guide that not only appealed aesthetically but also prioritised accessibility. It was important to choose colors that were visually appealing and suitable for users with impaired vision, especially considering the nature of dashboards.

![image](https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/e4fd98be-29ba-4774-ba48-012c911a8f90)

To ensure accessibility, especially for users with color vision deficiencies, I carefully selected colors for my dashboard that provide good contrast and are easily distinguishable. I tested these colors using the [Color Blindness Simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/), which allowed me to see how my design would appear to users with different types of color blindness. This process helped me choose a color scheme that is inclusive and effective for all users, ensuring that important information remains clear and readable regardless of visual impairments.

<details><summary>Color check results</summary>

<img src="https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/58d5be32-868b-4a01-bb70-5287df2207e8" width="300" height="auto">
<img src="https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/adec524a-314d-404c-bfa4-d1d66c9a3048)" width="300" height="auto">
<img src="https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/9018a048-6749-40e2-aacd-15cc9e3eea6c" width="300" height="auto">
<img src="https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/490f4979-27fd-475e-a28a-d47bb6c88e97" width="300" height="auto">
<img src="https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/ebf99bc7-6fe7-4a58-8b13-bbc2d7b4665b" width="300" height="auto">
<img src="https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/e35c30d8-bfae-4be5-afd6-31acfbdafa86" width="300" height="auto">

</details>


## Branding 
Considering branding, I made the decision to establish a proper name and logo for the product. Additionally, I included a login page as the product is intended for employees within a company. These branding elements added professionalism and identity to the product, reinforcing its purpose and significance within the organisational context.

<img src="https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/da4e9a0f-ee1f-4503-8d89-9bcffcb43313" width="300" height="auto">
<img src="https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/9be05b3b-64f8-4547-b433-352013c1944c" width="600" height="auto">


## Onboarding
In terms of design choices, my design mentor Wietse from Bankai expressed appreciation for the UI design I have shown. Building on this positive feedback, I decided to incorporate an onboarding process to guide users and clarify the purpose of the product. This addition aimed to improve user's understanding, particularly for new users.

![onboarding-ezgif com-video-to-gif-converter](https://github.com/inekezova/Improving-Data-Visualisation/assets/173777463/c1df1b93-e66f-48b7-bc52-6b070dd3465d)

## Design Challanges

1. Balancing Data Density with Clarity

The main design challenge I tackled finding a way to present a significant amount of data in a way that was both minimal (not overwhelming) and comprehensive (providing all the necessary information). 

To achieve this, I focused on a clean and uncluttered main view that displayed high-level departmental metrics. This provided a quick overview of overall performance across different areas. However, the true power of the design lies in its use of strategic hover pop-ups and levels of the product. Each pop-up acts as a window into deeper information, revealing detailed breakdowns, charts, or additional metrics relevant to that particular department. This approach allows users to access comprehensive information on demand, without cluttering the main view with excessive details.

2. Integrating EIP and PIP

Another design challenge I faced involved presenting employee impact projections (EIP) and project impact projections (PIP). Both projections were crucial for understanding the company's overall performance and strategic direction. However, displaying them in a clear and non-confusing way can overwhelm users.

Within the advanced analytics level 4 of my product, users can delve into either EIP or PIP data depending on their current focus. Bubble chart with pop-ups, allowing users to explore EIP and PIP data details in a minimal yet insightful way. The pop-ups reveal additional information like the effort levels, and impact, as well as AI generated insights for the metric.

3. Integration of AI Insights

Incorporating AI-generated insights into the user interface posed challenges in terms of clarity and relevance. 

I designed the presentation of AI insights to be contextually relevant and actionable. For projections like Employee Impact Projections (EIP) and Project Impact Projections (PIP), I used interactive charts (buble charts and table) displayed projections and impacts clearly. 

4. Maintaining Consistency Across Levels:

Ensuring a consistent user experience across all four levels of data visualisation was challenging, especially when each level serves a different depth of information. 

I maintained consistency by establishing a unified visual language across all levels. This included consistent color schemes, typography, and iconography that scaled appropriately with the depth of information. Each level maintained a similar layout structure, ensuring users could easily navigate and understand the interface regardless of the complexity of the data presented.