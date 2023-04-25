# Welcome to the chatgpt-on-azure wiki!

## Goals

1. A simple ChatGPT interface/application. 
1. Backed by Azure OpenAI APIs (Azure OpenAI Service)
1. Accessed by authenticated business, executive, and technical using corporate (Azure AD)
1. That saves user-specific chat history (Cosmos DB)
1. With the option for an AI COEs to log and analyze prompts/usage metrics to detect usage patterns. (Log Analytics / Power BI)
1. Customizable / brandable 

![image](https://user-images.githubusercontent.com/4627066/234056874-7d9deff3-869c-4794-8bd6-e0d1338767f0.png)


## Personas

* **User**: the typical end user of the ChatGPT interface. They leverage this app akin to an end user of the OpenAI ChatGPT web browser app (friendly to business users and technical users alike).
* **Admin**: someone building out and customizing this application for use at their company, including having done model deployment. We assume a software engineering skillset and has Microsoft.Authorization/roleAssignments/write permissions, such as [User Access Administrator](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles#user-access-administrator) or [Owner](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles#owner) within their Azure account on their Azure resources.