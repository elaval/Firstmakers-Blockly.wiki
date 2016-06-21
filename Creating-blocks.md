In Firstmakers-blocky we use money of the built-in blocks that come with blockly, and we also add a number of new blocks that have been created for working with Arduino and Firstmakers shields.

For a new block to b available (and to actually work), we need series of steps that are represented in the following diagram:

[[images/diagram01.png]]

## Block definition
The basic step for a Block to exist is to define it in Blockly.  This definition is made in Javascript using the Blockly.Blocks object with a property that identifies the new block.

For example, the definition of the "light_on" block is:

    // -----------
    // light_on
    // -----------
    Blockly.Blocks['light_on'] = {
        init: function() {
          this.appendDummyInput()
            .appendField(Blockly.Msg.FIRSTMAKERS_LIGHT_ON_TITLE)
            .appendField(new Blockly.FieldDropdown([[Blockly.Msg.FIRSTMAKERS_WHITE, "13"], [Blockly.Msg.FIRSTMAKERS_RED, "7"], [Blockly.Msg.FIRSTMAKERS_YELLOW, "5"], [Blockly.Msg.FIRSTMAKERS_GREEN, "4"]]), "COLOR_PIN");
          this.setPreviousStatement(true, null);
          this.setNextStatement(true, null);
          this.setColour(Blockly.Blocks.firstmakers.HUE);
          this.setTooltip(Blockly.Msg.FIRSTMAKERS_LIGHT_ON_TOOLTIP);
          this.setHelpUrl('http://www.firstmakers.com/');
      }
    };
 
For specific documentation on how to define new blocks in Blockly, check [[https://developers.google.com/blockly/guides/create-custom-blocks/define-blocks]].

In Firstmakers-Blockly we define all new blocks in the file _app.blocks.definitions.js_.

Most of the blocks are defined using the Javascript API (as in the 'light_on' example above), but some blocks are defined using a mixed format which also uses the JSON definition.  For example:

    // -----------
    // servo
    // -----------
    Blockly.Blocks['servo'] = {
      init: function() {
        this.jsonInit({
          "message0": Blockly.Msg.FIRSTMAKERS_SET_SERVO_TITLE,
          "args0": [
            {
              "type": "field_dropdown",
              "name": "PIN",
              "options": [["3", "3"], ["8", "8"], ["9", "9"], ["10", "10"],   ["11", "11"], ["12", "12"]]
            },
            {
              "type": "input_value",
              "name": "ANGLE",
              "check": "Number"
            }
          ],
        });
        this.setInputsInline(true);
        this.setPreviousStatement(true, null);
        this.setNextStatement(true, null);
        this.setColour(Blockly.Blocks.firstmakers.HUE);
        this.setTooltip(Blockly.Msg.FIRSTMAKERS_SET_SERVO_TOOLTIP);
        this.setHelpUrl('http://www.firstmakers.com/');
      }
    };

The 'this.jsonInit' instruction, allows to define a block message using the format "Set servo in pin %1 to %2 degrees" and a series of arguments (components) which will be replaced instead of the placeholders (%1, %2, ...). This is a flexible syntax that is suitable for using different languages that might use different order for the components.  For example, we could use "Set pin %1 to %2" in English and "Asignar %2 al pin %1" in Spanish.

## Multilanguage text
You might have noticed that in the examples of block definition above, we are not using explicit text but 

Blockly built-in blocks are defined in _/bower_components/google-blockly/blocks_compressed.js_.  First makers specific blocks are defined in file _app.blocks.definitions.js_

Each block has a definition of the Block's appearance (visual components) and the Javascript code it generates:


**Code generation**

    Blockly.JavaScript['light_on'] = function(block) {
      var pin = block.getFieldValue('COLOR_PIN');
      var code = 'fm_digitalWrite('+parseInt(pin)+', true);\n';
      return code;
    };