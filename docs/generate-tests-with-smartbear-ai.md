---
title: Generate Tests with SmartBear AI
description: Learn how to generate API test cases using SmartBear AI in ReadyAPI.
nav_order: 2
---

# Generate Tests with SmartBear AI [Beta]

ReadyAPI AI generates test cases from your API definition by using natural-language prompts. You import an API definition, describe the scenario you want to test, choose a response profile, select assertion types, and generate a test case that you can review, edit, and run.

> **Beta notice**  
> This feature is in beta and may change. Feedback is especially helpful when you encounter errors or unexpected results.

> **Note**  
> This beta release requires a license hosted in the SLM cloud environment. Support for on-premise SLM licensing is planned for future releases and general availability.

## Requirements

To generate tests with SmartBear AI, make sure the following requirements are met:

- You have a valid ReadyAPI license hosted in the SmartBear License Management (SLM) cloud environment.
- The machine running ReadyAPI has uninterrupted network access to SmartBear cloud services.

> **Note**  
> If you manage network access for ReadyAPI desktop clients, ensure that required SmartBear service URLs are allowed and not blocked by a firewall.

## Enable or disable SmartBear AI in ReadyAPI

ReadyAPI ships with SmartBear AI features enabled by default.

### Enable SmartBear AI from the ReadyAPI UI

1. Open **ReadyAPI**.
2. In the toolbar, select **Preferences**.
3. In the left pane, go to **Integrations** and select **SmartBear AI**.
4. Select **Enable SmartBear AI integration**.
5. Click **OK**.

After you enable SmartBear AI, the **Open SmartBear AI** button becomes active in the navigation bar. This button opens the **Generate Tests with SmartBear AI** dialog.

### Control SmartBear AI in managed deployments

Organizations that deploy ReadyAPI through managed images can also control SmartBear AI availability with a JVM option.

- Use the following JVM option: `-Dreadyapi.enable.ai.features=false`
- Set the value to `false` to turn off all AI features.

## Generate a test case with SmartBear AI

To create a test case with SmartBear AI:

1. Import an API definition.
2. Describe your test scenario in natural language.
3. Select a response profile.
4. Select the assertion types to include.
5. Click **Generate Test Case**.
6. Review and resolve validation errors, if any.
7. Run the generated test case.
8. Share feedback or report issues.

![SmartBear AI generate test dialog in ReadyAPI](/assets/images/smartbear-ai-generate-test-dialog.png)

*Generate Tests with SmartBear AI dialog in ReadyAPI*

## Describe your test scenario

Enter a natural-language description of the scenario you want to test. ReadyAPI uses this description to shape the request flow, data, and assertions included in the generated test case.

### Example scenario descriptions

- Create a test that creates a pet, updates it, and deletes it.
- After logging in, purchase a pet, verify the stock shows the pet is sold, and log out.
- Log in, create a pet named "Fido", set status to "sold", verify the pet status is sold, and log out.

## Select a response profile

Choose how SmartBear AI balances speed and analysis.

### Performance

Generates results quickly with lightweight processing. Use this profile for rapid iteration or less complex scenarios.

### Accuracy

Generates more detailed and deeply analyzed scenarios. This profile takes slightly longer but can produce more comprehensive results.

## Select assertion types

Add the assertion types you want SmartBear AI to include in the generated test case.

- **Validate HTTP Response Status**  
  Checks whether the test step receives an HTTP status code defined in the API specification.

- **Validate Swagger/OpenAPI Compliance**  
  Verifies whether the response matches the API definition.

  Supported specifications:
  - Swagger 2.0 (OpenAPI 2.0)
  - OpenAPI 3.0
  - OpenAPI 3.1

- **Validate Response SLA**  
  Checks whether the response arrives within a defined time limit.

## Generate test cases

After you complete the inputs, generate the test case. SmartBear AI creates test steps and assertions based on your scenario description and imported API definition.

The generated test case is added to the project workspace under **Functional Tests**. If needed, ReadyAPI creates a new project and adds an **AI-generated Test Suite** that contains the generated test case.

![ReadyAPI project navigator showing generated test case](/assets/images/readyapi-project-navigator.png)

*Generated test case displayed in the ReadyAPI project navigator*

## Review and resolve validation errors

SmartBear AI creates test cases from the imported API definition and your prompt. ReadyAPI parses the AI output and adds the generated test case to the project workspace.

If issues occur, ReadyAPI displays validation or parsing messages. Review these messages to identify missing data, incorrect formats, or schema mismatches.

## Review the generated test case

After the test case is generated:

- Run the test case and confirm that it executes successfully.
- Review assertions and verify that they pass or fail as expected.

If a test fails, check the following:

- The API definition is complete and valid.
- Requests and responses contain valid data.
- Assertion logs provide enough detail to identify the cause.

## Share feedback or report issues

You can submit feedback directly from the **Generate Tests with SmartBear AI** dialog in ReadyAPI.

If the issue prevents successful execution, submit a SmartBear Support request and include any relevant validation or parsing errors.

## Disable SmartBear AI in SLM

By default, SmartBear AI features are enabled for ReadyAPI in SmartBear License Management (SLM).

To disable SmartBear AI for all SLM users in your organization, submit a SmartBear Support request and include:

- **Issue Type:** Other
- **Request:** Disable SmartBear AI for your SLM organization
- **Details:** The exact SLM organization name

Disabling AI at the SLM level prevents users in your organization from accessing AI features in ReadyAPI.
