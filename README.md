# Release Information

- **Version**: 1.0.0

- **Certified**: Yes

- **Publisher**: Fortinet

- **Scope**: Analysis and Investigation, Insights

- **Verified with Models**: Fortinet FortiAI (AI model Medium)

# Summary Agent

Synthesizes outputs from previous workflow steps and generates a final human-readable summary in the requested format for analysis, decision-making, and reporting. 

## Installation

This agent installs along with the FortiAI solution pack.

## Configuration

**Required MCP Servers**: NA

<!-- > [!Note]
>
> Refer to [Configuring MCP Servers](https://docs.fortinet.com/document/fortisoar/8.0.0/administration-guide/823139/mcp-servers#Configure_MCP_Servers) on FortiSOAR platform documentation for information on configuring a custom MCP server.
>  -->

### Prerequisites

- The FortiAI solution pack must be installed and configured with the Fortinet FortiAI connector.

  - To configure the FortiAI solution pack, refer to the [FortiAI](https://github.com/fortinet-fortisoar/solution-pack-fortinet-advisor/) solution pack documentation.
  - To configure the Fortinet FortiAI connector, refer to the [Fortinet FortiAI](https://docs.fortinet.com/fortisoar/connectors/fortinet-fortiai) connector documentation.

> [!Note]
>
> FortiAI solution pack and Fortinet FortiAI connector are preconfigured out-of-the-box with FortiSOAR `v8.0.0`.
> 


## Input Parameters

The input must be provided as a JSON object.

| Parameter               | Description                                                                                        |
|-------------------------|----------------------------------------------------------------------------------------------------|
| `data`                  | List of structured outputs from previous workflow steps used as the source for summary generation. |
| `natural_language_task` | Instruction specifying what should be summarized, analyzed, or extracted from the provided data.   |
| `socrole`               | Define the analyst role used to interpret the execution results and tailor response guidance.      |


## Response

The output is returned as a JSON object.

| Parameter | Description                                                                |
|-----------|----------------------------------------------------------------------------|
| `status`  | Indicates whether the summary generation completed successfully or failed. |
| `summary` | Final narrative summary synthesized from the provided workflow outputs.    |

