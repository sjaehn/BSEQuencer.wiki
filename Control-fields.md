### Usage
You can select a control button by left clicking it in the toolbox. Set the button by **left** clicking at the desired position in the control fields (line 1 of the matrix). Left clicking the the button in the control fields for a second time will delete this button.  

By **right** clicking at a button in in the control fields you pick this button as it will be shown in the toolbox

### Buttons
There are 10 different control buttons you can use in B.SEQuencer. These buttons are grouped in three classes with different colors.

The colors define if a step is played, played mutely, or not played:

| Color | Feature |
| --- | --- |
| black | Mutely plays the step and continues playing with the next step. |
| green | Plays the step and continues playing with the next step. Optionally, it additionally handles an event defined by the buttons symbol. |
| red | Does not play the step but handles an event defined by the buttons symbol. |

The optional symbols contain information about how to continue after playing (or not playing) the step:

| Symbol | Feature |
| --- | --- |
| ▶ | Sets forward playing. |
| ◀ | Sets reverse playing. |
| ● | Sets a jump marker. It will be associated with its closest jump button (s). |
| ●● | Sets a general jump marker. It will be associated with all jump buttons, unless a ●-button is closer. |
| ▶▶● | Jumps to the next jump marker in forward direction associated with this jump button on its first passage. Continues normally on the second passage of this jump button. |
| ●◀◀ | Jumps to the next jump marker in backward direction associated with this jump button on its first passage. Continues normally on the second passage of this jump button. |
| ✖ | Skips the step and jumps to the next step in playing direction. |
| ◼ | Stops playing. |