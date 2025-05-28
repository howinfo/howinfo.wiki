## Comments about this new UI design

- Is it selected color affecting all of UI, like originally designed at Sailfish OS ? https://sailfishos.org
  - Google's M3 looks like that
- Does motion animation graphics make accessibility worse, creating sea sicness etc?
- Larger buttons etc UI elements, clearer hierarchy of UI elements
- Does this mean black and white images, using some selected color only, not showing full color image?
- Or is this like ugly color designs, with big cartoon characters style?

## The UI future is colourful and dimensional

- https://www.flarup.email/p/the-future-is-colourful-and-dimensional
- https://news.ycombinator.com/item?id=44103131
- https://xkcd.com/1172/

## iOS

- Trurrott: First Ring Daily podcast
  - https://www.youtube.com/watch?v=e8wJceqqDwU
  - https://www.youtube.com/playlist?list=PL0egHIdhpcUWa_Agg7lrq6HKe6yqAISmc
- Solarium Design: iOS 7, take 2, Skeema Mophic UI
- At ads is the new UI, that may make someone think to buy new device that supports the new UI
  - Used as an excuse to stop supporting some old devices, and encourage buying new device
  - While there is no real reason to discontinue supporting older devices
  - This trick has been used many times in the past, to market new devices, with new UI

## Google

- Material 3 Expressive Design https://m3.material.io where 15 news components, floating toolbar that can dock to each edge
  - https://io.google/2025/explore/technical-session-24
  - https://design.google/
  - Rounded buttons to square rounded buttons
  - Bigger buttons
  - Split button with menu
  - Button group with shape morph action, and connected groups
  - Speed Dial Fab Menu
  - Floating Action Button
  - Floating ToolBar with animation
    - Also vertically expandable
  - Image Carusell updates
  - Loading indicator as spinner selections
  - Wawy snake style progress indicator, like circular progress snake indicator
  - Navigation rail for expanding buttons, adapting to various screen sizes
  - These will be used at Gmail and FitBit
  - 35 new shapes
  - MotionSheme animations, use spring animation stack
  - Tonal surface colors
  - Variable width fonts from Google fonts
- Web for Material 3 Expressive will not be implemented, until they have maintainers https://github.com/material-components/material-web/discussions/5642#discussioncomment-13184965
- One of alternatives is mdui https://github.com/zdhxiong/mdui
- Or just use Fluent UI, that maybe is most complete https://github.com/microsoft/fluentui/
  - https://fluent2.microsoft.design/
- Fluid Framework
  - https://fluidframework.com
  - https://github.com/microsoft/FluidFramework

## Samsung

- OneUI 7 at Galaxy S20+

---

# Q: What component system does Microsoft use to embed chat, Excel etc to teams?

A: Microsoft employs a multifaceted approach rather than a single component system to embed features like chat, Excel, and other collaborative experiences into Microsoft Teams. Several key technologies and frameworks work in concert to enable this:

1.  **Fluid Framework:** This is a foundational technology for creating highly interactive and real-time collaborative experiences. Fluid components are live, shareable pieces of content (like lists, tables, or even parts of applications) that can be embedded across Microsoft 365 apps, including Teams, Outlook, and Whiteboard. Microsoft Loop components are a prominent example built on the Fluid Framework, allowing users to co-edit content seamlessly within Teams chats and channels.

2.  **Live Share SDK:** Built on top of the Fluid Framework, the Live Share SDK is specifically designed to transform applications into collaborative multi-user experiences within Teams meetings. It enables developers to synchronize application state, media (co-watching videos, co-listening to audio), and even add shared inking or cursor experiences with minimal backend code. This is crucial for embedding interactive tools directly into the meeting stage.

3.  **Microsoft Graph API:** This is the gateway to data and intelligence in Microsoft 365. It allows developers to access and integrate Microsoft 365 services, including Teams chat, channels, files (like Excel spreadsheets stored in SharePoint or OneDrive), user information, and calendar data. Embedding chat functionality or displaying Excel data often involves using Microsoft Graph APIs to fetch, display, and interact with this information.

4.  **Teams JavaScript client library (TeamsJS SDK):** This SDK is essential for any application that runs within the Microsoft Teams client. It provides the necessary APIs for an embedded application (often a web app running in a tab) to interact with the Teams environment, such as accessing context (like the current channel or user), enabling single sign-on (SSO), and invoking Teams-specific functionalities like dialogs or task modules.

5.  **Azure Communication Services (ACS):** For more custom communication scenarios, ACS can be integrated. It provides APIs for voice, video, chat, and SMS, which can be used to build custom communication experiences that can interoperate with or be embedded within Teams. For instance, a custom application might use ACS for its chat backend while integrating with Teams users and channels.

6.  **SharePoint Framework (SPFx):** SPFx is a popular development model for building client-side web parts and extensions that can be hosted in SharePoint and also seamlessly exposed as tabs or personal apps within Microsoft Teams. This allows developers to build components that can leverage SharePoint's content management and data storage capabilities while providing a user interface within Teams. Embedding an Excel-like experience or a custom data visualization could be done using SPFx.

7.  **Adaptive Cards:** While not a full component system in the same way as Fluid or SPFx, Adaptive Cards play a vital role in presenting rich, interactive snippets of UI within Teams chats and channels. They are an open card exchange format enabling developers to exchange UI content in a common and consistent way. Bots and connectors often use Adaptive Cards to display information and gather input from users.

8.  **Tabs, Bots, and Message Extensions:** These are the core extensibility points in Microsoft Teams.
    * **Tabs** are essentially web pages embedded within Teams channels, group chats, or personal scopes. This is a common way to embed larger applications or services, including Excel Online or custom dashboards.
    * **Bots** allow for conversational interactions.
    * **Message extensions** enable users to interact with external services directly from the compose box or from messages.

**How Excel is typically embedded:**

* **As a Tab:** Users can add an Excel file (stored in SharePoint or OneDrive) directly as a tab in a Teams channel or chat. This embeds the Excel for the web experience.
* **Via Fluid Components/Loop:** Portions of Excel data or simple tables can be represented as Fluid components for real-time co-editing within a chat.
* **Through Microsoft Graph:** Custom applications can use Microsoft Graph to read and write Excel data, presenting it within a custom UI embedded in Teams.

In summary, Microsoft's strategy for embedding features in Teams relies on a rich ecosystem of SDKs, APIs, and frameworks that cater to different needs, from real-time collaborative components (Fluid, Live Share) to data access (Microsoft Graph) and UI integration (TeamsJS, SPFx, Adaptive Cards).

---

# Q: How Trello integrates with Teams?

A:

## Trello and Microsoft Teams: A Powerful Integration for Seamless Collaboration

Trello and Microsoft Teams, two popular collaboration tools, can be seamlessly integrated to streamline workflows and enhance team productivity. This integration allows users to manage their Trello boards and cards directly within the Microsoft Teams environment, eliminating the need to switch between applications and fostering a more unified workspace.

### Key Features and Benefits of the Integration

The integration of Trello with Microsoft Teams offers a range of features designed to bring your project management directly into your communication hub:

* **Trello Boards as Teams Tabs:** Embed your Trello boards directly as tabs within your Teams channels. This provides a centralized and always-visible location for your team to track project progress, view task lists, and access card details without leaving Teams.

* **Create and Manage Trello Cards in Teams:** You can create new Trello cards directly from messages in your Teams channels. This is particularly useful for turning conversations and action items into trackable tasks on your Trello board. Furthermore, you can edit existing cards, move them between lists, set due dates, and add members directly from the Teams interface.

* **Actionable Trello Notifications:** Receive notifications from Trello directly in your Teams channels or in a personal chat with the Trello bot. This keeps the entire team updated on key activities such as new card creations, comments, and upcoming deadlines, ensuring everyone stays in the loop.

* **Search and Share Trello Cards:** Easily search for specific Trello cards using keywords and share them in your Teams conversations. This facilitates quick reference to tasks and discussions, providing context and clarity to your team's communication.

* **The Trello Personal App:** Beyond channel-specific integrations, the Trello personal app in Teams provides a dedicated space to view all of your assigned cards and boards in one place, offering a personalized overview of your workload.

* **Enhanced Automation with Power-Ups and Connectors:** For more advanced workflows, you can leverage Trello Power-Ups and third-party integration platforms like Zapier or Pabbly Connect. This allows you to create custom automations, such as automatically creating a Trello card when a specific keyword is mentioned in a Teams channel or sending a detailed notification to a specific channel when a card is moved to a "Done" list.

### Setting Up the Trello Integration in Microsoft Teams

Integrating Trello with Microsoft Teams is a straightforward process:

1.  **Install the Trello App:** Navigate to the "Apps" section in your Microsoft Teams client and search for "Trello." Click on the Trello app and add it to your desired team or as a personal app.
2.  **Add the Trello Tab to a Channel:** In the channel where you want to add a Trello board, click the "+" icon to add a new tab. Select "Trello" from the list of available apps.
3.  **Connect Your Trello Account:** You will be prompted to log in to your Trello account and authorize the integration.
4.  **Select a Board:** Choose the Trello board you wish to display in the tab.
5.  **Configure Notifications:** You can configure the Trello connector to receive specific notifications within a channel. This allows you to customize which Trello activities trigger a notification in Teams.

By bringing the visual and intuitive project management capabilities of Trello into the collaborative communication environment of Microsoft Teams, this integration empowers teams to stay organized, focused, and productive.

---

# Q: What companies are using Fluid Framework?

## Microsoft and a Growing Number of Companies Embracing Fluid Framework for Collaborative Experiences

Microsoft stands as the most prominent company utilizing its own Fluid Framework, integrating it across its suite of products to power real-time collaboration. However, the open-source nature of the framework is fostering a growing ecosystem of other companies adopting it to build seamless, shared experiences into their own applications.

**Microsoft's extensive use of Fluid Framework** is evident in key applications within its Microsoft 365 ecosystem. This includes:

* **Microsoft Teams:** Fluid components in Teams chats allow users to create and edit lists, tables, and notes in real-time, directly within the conversation flow. This eliminates the need to switch between different applications for simple collaborative tasks.
* **Office.com and Outlook:** The framework powers collaborative features within web versions of Office applications and is being integrated into Outlook for more dynamic email and calendaring experiences.
* **Whiteboard and Loop:** Microsoft's Whiteboard application and the newer Microsoft Loop, a dedicated collaborative workspace, are built upon the core principles of the Fluid Framework, enabling freeform, real-time co-creation.

Beyond Microsoft's internal adoption, several other companies have publicly announced their use of or partnership with the Fluid Framework team. One notable example is **Mural**, a popular online visual collaboration platform. By leveraging Fluid Framework, Mural aims to enhance its real-time capabilities and provide a more seamless experience for its users engaged in virtual whiteboarding and brainstorming sessions.

Another key partner is **Infragistics**, a provider of user interface (UI) and user experience (UX) tools. They have collaborated with Microsoft to create a Fluid-powered version of their design tool, **Indigo.Design**. This integration allows for real-time co-designing and prototyping, enabling multiple users to work on the same design file simultaneously.

While the list of publicly announced adopters is still growing, the open-source availability of the Fluid Framework on GitHub encourages experimentation and adoption by a wide range of developers and companies. As the technology matures, it is anticipated that more organizations will leverage its capabilities to build the next generation of collaborative applications.
## The Fluid Framework: A Growing Ecosystem of Collaborative Applications

The Fluid Framework, a powerful open-source platform for building real-time collaborative applications, is steadily gaining traction across the tech industry. While still a relatively new technology, its ability to enable seamless, low-latency co-authoring experiences has led to its adoption by a range of companies, from tech giants to specialized industry leaders.

**Microsoft**, as the originator of the framework, is naturally its most prominent user. The company is deeply integrating Fluid Framework into its own suite of products to power its collaborative features. Key examples include:

* **Microsoft Loop:** This application is fundamentally built on the Fluid Framework, offering a flexible canvas with portable components that stay in sync across different applications.
* **Microsoft Teams:** Fluid components are being integrated into Teams chats and meetings, allowing for real-time collaboration on lists, tables, and notes without leaving the conversation.
* **Microsoft Whiteboard:** The digital canvas application leverages Fluid to enable simultaneous drawing and ideation for all participants.
* **Outlook:** Fluid components are being incorporated into emails, transforming static messages into dynamic, collaborative documents.
* **Office.com:** The web-based versions of Office applications are increasingly utilizing Fluid for their co-authoring capabilities.

Beyond Microsoft's own ecosystem, the open-source nature of the Fluid Framework has encouraged its adoption by other innovative companies. Two of the most frequently cited partners are:

* **Hexagon:** A global leader in digital reality solutions, Hexagon is using the Fluid Framework to build collaborative features into its software for industries like manufacturing, infrastructure, and public safety. This allows for real-time data sharing and interaction on complex 2D and 3D models.

* **Autodesk:** A major player in design and engineering software, Autodesk is leveraging the Fluid Framework to enhance collaboration within its applications. This enables multiple users to work together on intricate designs and models in real-time, improving efficiency and communication in the design process.

The release of Fluid Framework 2.0 is expected to further accelerate its adoption by making it even easier for developers to build and integrate collaborative experiences into their applications. As the framework matures and the developer community grows, it is anticipated that a wider and more diverse range of companies will begin to implement this powerful technology to foster more dynamic and interactive user experiences.