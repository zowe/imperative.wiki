<div class="WordSection1">

# <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Release Notes</span>

Brightside Command Line Interface (Brightside CLI) lets application developers interact with the mainframe in a format that is natively familiar to them. Brightside CLI helps to increase overall productivity, reduce the learning curve for developing mainframe applications, and exploit the ease-of-use of off-platform tools. Brightside CLI lets application developers use common tools such as Integrated Development Environments (IDEs), shell commands, bash scripts, and build tools for mainframe development. It provides a set of utilities and services for application developers who need to quickly become efficient in supporting and building z/OS applications.

Brightside CLI provides the following benefits:

*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">Enables and encourages developers with limited z/OS expertise to build, modify, and debug z/OS applications.</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">Fosters the development of new and innovative tools from a personal computer that can interact with z/OS operating systems.</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">Ensure that business critical applications running on z/OS can be maintained and supported by existing and generally available software development resources.</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">Provides a more streamlined way to build software that integrates with z/OS platforms. </span>

The following sections explain the key features and details for Brightside CLI:

<div>

*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">[Solution Video](#ReleaseNotes-SolutionVideo)</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">[Brightside CLI Capabilities](#ReleaseNotes-bscliCapabilities)</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">[Supported Platforms](#ReleaseNotes-SupportedPlatforms)</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">[Brightside CLI Early Access Preview](#ReleaseNotes-BrightsideCLIEarlyAccessPr)</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">[Participate in the Brightside CLI Community ](#ReleaseNotes-ParticipateinthebscliCommu)</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">[Known Issues](#ReleaseNotes-KnownIssuesknownIssues)</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">[Third-Party Software Agreements](#ReleaseNotes-Third-PartySoftwareAgreeme)</span>

</div>

<div>

<div>

**Note:** For installation, upgrade, and software requirements, see [Installing.](../../../display/CMFAAS10/Installing)

</div>

</div>

## <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Solution Video</span>

Watch this short video about how Brightside CLI works. 

## <span style="mso-fareast-font-family:
&quot;Times New Roman&quot;"><iframe class="youtube-player" type="text/html" style="height:300px;width:400px" src="file://www.youtube.com/embed/0MvAv5ApolI%3fwmode=opaque" frameborder="0"></iframe>Brightside CLI Capabilities</span>

With Brightside CLI, you can interact with z/OS remotely in the following ways:

*   **<span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Interact with mainframe files</span>** <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Create, edit, download, and upload mainframe files (data sets) directly from Brightside CLI.</span>
*   **<span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Submit jobs</span>** <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Submit JCL from data sets or local storage, monitor the status, and view and download the output automatically.</span>

<span style="font-size:10.0pt;
mso-bidi-font-size:12.0pt;font-family:Symbol;mso-fareast-font-family:Symbol;
mso-bidi-font-family:Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;"></span></span></span> **Issue TSO and z/OS console commands**
Issue TSO and console commands to the mainframe directly from Brightside CLI.

*   **<span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Provision mainframe environments</span>** <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Exploit z/OSMF cloud provisioning features to provision environments on-demand.</span>

<span style="font-size:10.0pt;
mso-bidi-font-size:12.0pt;font-family:Symbol;mso-fareast-font-family:Symbol;
mso-bidi-font-family:Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;"></span></span></span> **Integrates z/OS actions**
Build local scripts that accomplish both mainframe and local tasks. 

*   **<span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Produce responses as JSON documents</span>** <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Return data in JSON format on request for consumption in other programming languages.</span>

For more information about the available functionality in Brightside CLI, see [Brightside CLI Command Groups](../../../display/CMFAAS10/Brightside+CLI+Command+Groups).

## <span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Supported Platforms</span>

**Workstations:** You can install Brightside CLI on any Windows, macOS, and Linux operating system that supports Node.js version 6 or later.

<div>

<div>

**Note:** CA Technologies does not maintain the prerequisite software that Brightside CLI requires. You are responsible for updating Node.js and other prerequisites on your personal computer or workstation. We recommend that you update Node.js regularly to the latest Long Term Support (LTS) version.

</div>

</div>

**Mainframe systems:**<span class="anchor"> Brightside CLI was designed and tested to integrate with z/OS Management Facility (z/OSMF) running on IBM version 2.2 z/OS mainframe systems.</span>

## <span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Brightside CLI Early Access Preview</span>

The Brightside CLI Early Access Preview lets early adopters preview Brightside CLI. The Release Notes describes new features as they become available.

Brightside CLI is under continuous development and might have periodic updates. For information about how to determine your current Brightside CLI version and apply updates, see [Install Brightside CLI.](../../../display/CMFAAS10/Install+Brightside+CLI)

### <span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Experimental Commands</span>

The Brightside CLI Early Access Preview contains features that are still under development and have not been tested to GA quality. You can enable or disable these commands. The experimental commands are disabled by default.

<div>

<div>

**Important!**  You might encounter problems when using experimental commands. 

</div>

</div>

For more information, see [Enable and Disable Experimental Commands](../../../display/CMFAAS10/Enable+and+Disable+Experimental+Commands).

## <span class="anchor"><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Participate in the Brightside CLI Community </span></span><span style="mso-fareast-font-family:
&quot;Times New Roman&quot;"></span>

We want to know what you think about Brightside CLI. You can become a part of the Brightside CLI community by participating in the [Brightside CLI project on validate.ca.com](https://validate.ca.com/project/version/item.html?cap=13283cc32fd9439c85aeb18bba4ac1f6&arttypeid=%7B4109d6e9-6c06-448b-8eb2-6601a5616391%7D&artid=%7B5ACC31C0-2176-437F-B06B-8C572D48C76C%7D).

Visit the Brightside CLI project on Validate.ca.com and navigate to the relevant section where you can provide the following types of feedback:

<span style="font-size:10.0pt;
mso-bidi-font-size:12.0pt;font-family:Symbol;mso-fareast-font-family:Symbol;
mso-bidi-font-family:Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;"></span></span></span> **Suggestions:** Provide general feedback and make suggestions for product enhancements.

<span style="font-size:10.0pt;
mso-bidi-font-size:12.0pt;font-family:Symbol;mso-fareast-font-family:Symbol;
mso-bidi-font-family:Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;"></span></span></span> **Questions:** Ask questions about the product.

*   **<span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Defect Reports:</span>** <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Report defects that you encounter when using the product.</span>

<span style="font-size:10.0pt;
mso-bidi-font-size:12.0pt;font-family:Symbol;mso-fareast-font-family:Symbol;
mso-bidi-font-family:Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;"></span></span></span> **User Forums:** Participate in forums with other Brightside CLI early adopters.

Alternatively, you can add comments at the bottom of this DocOps page to provide feedback on your experience with the product and documentation.

## <span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Known Issues</span><span id="ReleaseNotes-knownIssues"></span>

The following issues are known to exist in this release of Brightside CLI:

*   **<span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Additional syntax required to complete macOS and Linux installations.</span>** <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Depending on how you configured Node.js on Linux or Mac, you might need to add the prefix</span>`<span style="font-size:10.0pt">sudo </span>`<span style="mso-fareast-font-family:&quot;Times New Roman&quot;">before the </span>`<span style="font-size:10.0pt">npm install -g</span>`<span style="mso-fareast-font-family:&quot;Times New Roman&quot;"> command or the </span>`<span style="font-size:10.0pt">npm uninstall -g</span>`<span style="mso-fareast-font-family:&quot;Times New Roman&quot;"> command. This step gives Node.js write access to the installation directory.</span>

<span style="font-size:10.0pt;
mso-bidi-font-size:12.0pt;font-family:Symbol;mso-fareast-font-family:Symbol;
mso-bidi-font-family:Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;"></span></span></span> **The  **`**<span style="font-size:10.0pt">npm install -g</span>**`** command might fail several times due to an **`**<span style="font-size:10.0pt">EPERM</span>**`** error (Windows).**

This behavior is due to a problem with Node Package Manager (npm) on Windows. There is an open issue on the npm GitHub repository to fix the defect.

If you encounter this problem, some users report that repeatedly attempting to install Brightside CLI yields success. Some users also report success using the following workarounds:

*   <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Issue the </span>`<span style="font-size:10.0pt">npm cache clean</span>`<span style="mso-fareast-font-family:&quot;Times New Roman&quot;"> command.</span>
*   <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Uninstall and reinstall Brightside CLI. For more information, see [Install BrightSide CLI](../../../display/CMFAAS10/Install+Brightside+CLI).</span>
*   <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Issue the </span>`<span style="font-size:10.0pt">npm install -g brightside --no-optional</span>`<span style="mso-fareast-font-family:&quot;Times New Roman&quot;"> command.</span>

<span style="font-size:10.0pt;
mso-bidi-font-size:12.0pt;font-family:Symbol;mso-fareast-font-family:Symbol;
mso-bidi-font-family:Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;"></span></span></span> **The** `**<span style="font-size:10.0pt">npm install -g</span>**`** command might fail due to an **`**<span style="font-size:10.0pt">npm ERR! Cannot read property 'pause' of undefined</span>**`** error.**

This behavior is due to a problem with Node Package Manager (npm). If you encounter this problem, revert to a previous version of npm that does not contain this defect. To revert to a previous version of npm, issue the following command:

`<span style="font-size:10.0pt">npm install npm@5.3.0 -g</span>`

<span style="font-size:10.0pt;
mso-bidi-font-size:12.0pt;font-family:Symbol;mso-fareast-font-family:Symbol;
mso-bidi-font-family:Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;"></span></span></span> **Node.js commands do not respond as expected.**

When you try to issue node commands and you do not receive the expected output, there might be a program that is named _node_ on your path. The Node.js installer automatically adds a program that is named _node_ to your path. When there are pre-existing programs that are named _node_ on your computer, the program that appears first in the path is used. To correct this behavior, change the order of the programs in the path so that Node.js appears first.

To report product defects, visit [Brightside CLI project on validate.ca.com](https://validate.ca.com/project/version/item.html?cap=13283cc32fd9439c85aeb18bba4ac1f6&arttypeid=%7B4109d6e9-6c06-448b-8eb2-6601a5616391%7D&artid=%7B5ACC31C0-2176-437F-B06B-8C572D48C76C%7D) and click **Defects** from the **Feedback** menu.

To report documentation issues or make suggestions, place your comments in the Comments section at the bottom of the applicable documentation page.

## <span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Third-Party Software Agreements</span>

 Brightside CLI uses the following third-party software:

*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">ag-grid</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">body-parser</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">chalk</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">cli-table2</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">csv</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">definitelytyped</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">express</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">filewatcher</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">getmdl-select</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">glob</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">i18n</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">jsonschema</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">js-yaml</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">levenshtein</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">lodash</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">log4js</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">material-design-lite</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">mustache</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">Nested-property</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">node.js</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">node-forge</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">node-progress</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">node-tmp</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">opn</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">prettyjson</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">prompt</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">reflect-metadata</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">rimraf</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">simple-ssh</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">stack-trace</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">string-argv</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">wrap-ansi</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">yamljs</span>
*   <span style="mso-fareast-font-family:
         &quot;Times New Roman&quot;">yargs</span>

<div>

<div>

**Note:** All trademarks, trade names, service marks, and logos referenced herein belong to their respective companies.

</div>

</div>

To read each complete license, <span class="confluence-link">[download the attached zip file](../../../download/attachments/417294291/Brightside_CLI_TPSRs.zip%3fversion=1&modificationDate=1515522118793&api=v2)</span>[. ](https://docops.ca.com/)

<div>

<div>

**Note:** For all Early Access Preview releases of Brightside CLI, download the TPSRs from the [Brightside CLI project on validate.ca.com](https://validate.ca.com/project/version/item.html?cap=13283cc32fd9439c85aeb18bba4ac1f6&arttypeid=%7B4109d6e9-6c06-448b-8eb2-6601a5616391%7D&artid=%7B5ACC31C0-2176-437F-B06B-8C572D48C76C%7D).

</div>

</div>

</div>