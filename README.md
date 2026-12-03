# Lab 17.1: CI/CD Pipelines Analysis

## 1. The “Why”: Business Value of CI/CD

The most important business reason for adopting a CI/CD pipeline is the ability to deliver reliable software efficiently. Automating repetitive development and deployment tasks reduces human error and allows developers to dedicate more time to improving application features. Instead of discovering problems after customers experience them, automated testing helps identify issues earlier. This approach reduces downtime, protects customer satisfaction, and allows businesses to introduce improvements without unnecessarily disrupting existing services.

## 2. The “How”: Continuous Integration vs. Continuous Deployment

Continuous Integration (CI) involves frequently integrating code changes into a shared repository and automatically running builds and tests to verify functionality. Continuous Deployment (CD) takes successfully validated code and automatically releases it into production without requiring manual approval.

The transition occurs after the code passes the required integration checks. For example, in my proposed High Fashion MERN application, updates to the voting feature could trigger automated tests that verify vote submission and database functionality. Once the required checks pass, the deployment pipeline could release the updated application.

## 3. Tool Comparison: GitHub Actions

I would recommend GitHub Actions for a small, budget-conscious startup already using GitHub. According to Alex Aslam's article, GitHub Actions integrates directly with existing repositories, allowing developers to configure automation without migrating their code to another platform.

Additionally, the article identifies a free monthly allowance of 2,000 Linux runner minutes, which could help startups manage operational expenses. Its marketplace also provides reusable workflows and actions that simplify integration with platforms such as Vercel and AWS. These advantages make GitHub Actions a practical choice for smaller development teams.

## 4. Flexibility vs. Simplicity

Jenkins would be particularly beneficial for a large fashion retailer operating legacy inventory systems, private databases, and customized internal applications. Such an organization might require specialized deployment scripts, proprietary testing tools, and dedicated infrastructure to satisfy operational and security requirements.

Jenkins offers extensive customization through plugins and configurable pipelines, allowing developers to accommodate these complex requirements. Although maintaining Jenkins requires additional resources, its infrastructure control and adaptability could justify the investment.

## 5. Personal Connection

While developing my TaskMaster RESTful API, I manually tested authentication, project management, task management, and authorization endpoints using Postman. Repeating these tests after modifying the application required additional time and attention.

A GitHub Actions pipeline could automate these checks using Newman to execute a Postman collection against a dedicated test environment whenever code changes are pushed. Failed tests could prevent changes from progressing toward deployment. I could apply this same strategy to my High Fashion application to verify authentication, fashion brand information, and voting functionality before releasing updates.

## Written and Video References

- https://dev.to/alex_aslam/github-actions-vs-gitlab-ci-vs-jenkins-which-cicd-tool-fits-your-stack-21d6
- https://www.youtube.com/watch?v=scEDHsr3APg
- https://youtu.be/YLtlz88zrLg?feature=shared