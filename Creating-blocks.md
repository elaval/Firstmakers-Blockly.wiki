The definition of new blocks ...

[[images/diagram01.png]]


# Firstmakers Blocks 
Blockly built-in blocks are defined in _/bower_components/google-blockly/blocks_compressed.js_.  First makers specific blocks are defined in file _app.blocks.definitions.js_

Each block has a definition of the Block's appearance (visual components) and the Javascript code it generates:

**Block definition**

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
  
**Code generation**

    Blockly.JavaScript['light_on'] = function(block) {
      var pin = block.getFieldValue('COLOR_PIN');
      var code = 'fm_digitalWrite('+parseInt(pin)+', true);\n';
      return code;
    };