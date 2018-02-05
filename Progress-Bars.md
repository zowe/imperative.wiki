<<<<<<< HEAD
Progress Bars

=======
>>>>>>> 8b16f783aea5927aa471d50a6910452b1d02cc5d
With Imperative CLI Framework, CLI developers can implement progress bars that display as commands execute. This capability lets users know the status of long-running commands. The following list describes a few examples of long-running commands:

* The process of executing multiple web requests in a row in sequence
* The process of reading, analyzing, uploading, or downloading files

To implement progress bars, follow these steps:

1. Open the handler file for the command on which you want to display a progress bar.
2. From the handler file, start the progress bar by passing in `a simple ITaskWithStatus object`.
3. Update the completion percentage and status messages by updating the required fields for the object.
<<<<<<< HEAD
**Example:**

```import {ICommandHandler, IHandlerParameters, Imperative, ITaskWithStatus, TaskProgress, TaskStage} from "imperative-cli";
=======
Example:
```
import {ICommandHandler, IHandlerParameters, Imperative, ITaskWithStatus, TaskProgress, TaskStage} from "imperative-cli";
>>>>>>> 8b16f783aea5927aa471d50a6910452b1d02cc5d

import {setTimeout} from "timers";

export class Handler implements ICommandHandler {
  public process(commandParameters: IHandlerParameters): Promise<void> {
    return new Promise<void>((commandComplete) => {
      Imperative.api.additionalLogger("another").debug("User wanted a goodbye.");
      // start a progress bar with a status object - you can produce and maintain
      // this status object in your API so that a progress bar can be updated live for the user
      const status: ITaskWithStatus = {
        statusMessage: "Preparing to say goodbye...",
        percentComplete: TaskProgress.TEN_PERCENT, // you can just use a number if you'd like rather than TaskProgress constants
        stageName: TaskStage.IN_PROGRESS
      };
      commandParameters.response.startProgressBar(status);
      const oneSecond = 1000; // milliseconds

      // wait a second, then update the progress bar
      setTimeout(() => {
        status.statusMessage = "Saying goodbye...";
        status.percentComplete = TaskProgress.FIFTY_PERCENT;

        // wait another second, then finish the progress bar
        setTimeout(() => {
          commandParameters.response.finishProgressBar();
          if (commandParameters.arguments.name) {
            commandParameters.response.writeMessage("Goodbye " + commandParameters.arguments.name);
          } else {
            commandParameters.response.writeMessage("Goodbye!");
          }
          commandComplete();
        }, oneSecond);
      }, oneSecond);
    });
  }
}

module.exports = Handler;
```