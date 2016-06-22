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

Multilanguage text

You might have noticed that in the examples of block definition above, we are not using explicit text but soemthing like this:

Blockly.Msg.FIRSTMAKERS_LIGHT_ON_TITLE

This is a message identifier that will be translated into the defintive text depending on the selected language.

The initial version of Firstmakers-Blockly comes suports English and Spanish. The respective messages are defined in files 

translations/firstmakersBlocks/en-js
translations/firstmakersBlocks/es-js

Example of message definition:

English

Blockly.Msg.FIRSTMAKERS_MOTOR_DIRECTION_TITLE = "direction of DC motor %1 is %2";
Blockly.Msg.FIRSTMAKERS_MOTOR_DIRECTION_FORWARD = "forward";
Blockly.Msg.FIRSTMAKERS_MOTOR_DIRECTION_BACKWARD = "backwards";

Spanish

Blockly.Msg.FIRSTMAKERS_MOTOR_DIRECTION_TITLE = "dirección de motor %1 hacia %2";
Blockly.Msg.FIRSTMAKERS_MOTOR_DIRECTION_FORWARD = "adelante";
Blockly.Msg.FIRSTMAKERS_MOTOR_DIRECTION_BACKWARD = "atrás";

The tooltip message for the blocks is also defined here and it needs much improvement (help is appreciated).

The code for actually loading the specific language definition is located in controller.js through the function _setLanguage_

    /**
     * Sets the interface language
     */
    function setLanguage(langKey) {
        var deferred = $q.defer();
        
        myself.selectedLanguage = langKey;
        $translate.use(langKey);
      
         // Load Blockly's language strings.

        // Load msg definitions for the specified language (Ex msg/js/en.js)
        $http.get('./bower_components/google-blockly/msg/js/'+langKey+'.js')
        .then(function(res) {
            var blocklyMainMsgCode = res.data;
            eval(blocklyMainMsgCode);
            
            // Load firstmakers msg definitions for the specified language (Ex msg/js/en.js)
            return $http.get('./translations/firstmakersBlocks/'+langKey+'.js')
        })
        .then(function(res) {
            var blocklyFirstmakersMsgCode = res.data;
            eval(blocklyFirstmakersMsgCode);
            deferred.resolve();
        })
        .catch(function(err) {
            deferred.reject(err);
        }) 
        
        return deferred.promise;
    }

New languages could be defined if the respective language file is provided and the language is added to the interface (index.hml).

        <li ng-class="{'active': controller.selectedLanguage == 'en'}"><a ng-click="controller.changeLanguage('en')" href="#" translate="BUTTON_LANG_EN"></a></li>  

Toolbox definition

The actual list of available Blocks and the definitions of its categories is done in the tolbox.xml file.

    <xml id="toolbox" style="display: none">
      <category name="CAT_CONTROL" colour="120">
        <block type="wait"></block> 
        <block type="on_key"></block>    
        <block type="controls_repeat_forever"></block>
        <block type="controls_repeat_ext">
            <value name="TIMES">
              <block type="math_number">
                <field name="NUM">3</field>
              </block>
            </value>
        </block>
        <block type="controls_whileUntil"></block>
      </category>
      ...
      <category name="CAT_FIRSTMAKERS" colour="210" >
        <block type="light_on"></block>      
        <block type="light_off"></block> 
        <block type="buzzer_on"></block>      
        <block type="buzzer_off"></block> 
        
        <block type="potentiometer"></block> 
        <block type="temperature_sensor"></block> 
        <block type="light_sensor"></block> 
        <block type="audio_sensor"></block> 
        <block type="humidity_sensor"></block> 
        <block type="infrared_sensor"></block> 
        
        <block type="button"></block> 
        <block type="digital_pin_on"></block>      
        <block type="digital_pin_off"></block> 
        <block type="read_digital_pin"></block>     
        <block type="read_analog_pin"></block>     
        <block type="servo">
          <value name="ANGLE">
            <block type="math_number">
              <field name="NUM">180</field>
            </block>
          </value>
        </block> 
        <block type="motor_config"></block> 
        <block type="motor_speed">
          <value name="SPEED">
            <block type="math_number">
              <field name="NUM">100</field>
            </block>
          </value>
        </block> 
        <block type="motor_direction"></block> 
      </category>
		...
    </xml>


## Blockly interpreter

Some implementations of Blockly could make a direct generation and execution of the code. Firstmakers-Blockly uses the Blockly Javascript interpreter (TODO: Add link) for several reasons:

* With the interpreter we can higlight the code that is being executed (which is useful for understanding how the code works)
* The interpreter offers allows to manage Javascript sync calls (for example stop the code execution while waiting for a callback during a setTimeout function - which isused to implement a wait command).
* The interpreter offers an isolated scope (sandbox) for the execution of Javascript functions.  This allows us to manage the call fo external modules/libraries without the risk of conflict with global definitons.

The definition/configuration of the Blockly interpreter behaviour is made in the file 

services/blockly.service.js

Here we define the API for javascript calls that we have defined in our Blockly blocks.

For example, the block 'light_on' when set to turn on the white light generates the following Javascript code:

    fm_digitalWrite(13, true);

This is a Javascript command that would turn on digital pin 13.  This is obvously not a standard Javascrit Command, so the interpreter needs to define how to handle it.

The function initApi in services/blockly.service.js in in charge of this definitions

    function initApi(interpreter, scope) {
        var wrapper;
        ...
    }


Here you will find definitions such as:


    // digitalWrite(pin,state)
    wrapper = function(pin,value) {
      pin = pin ? pin.toNumber() : 13;
      value = value ? value.toBoolean() : fal    
      return interpreter.createPrimitive(DeviceCommandService.digitalWrite(pin,value));
    };
    interpreter.setProperty(scope, 'fm_digitalWrite',
        interpreter.createNativeFunction(wrapper));

How does this work?

Whenever the interpreter finds a call to the function fm_digitalWrite(pin, value) in our code, it will call a the function 

     DeviceCommandService.digitalWrite(pin,value);


DeviceCommandService is and AngularJS service that we have created to deal with commands that sre related to our physical or virtual devices (more on this in another page). 

The Firstmakers Javascript commands that are recognised by the interpreter are:

* alert(text) - Calls the prompt command with 
* prompt(text)
* fm_potentiometer() - Gets the value of the potentiometer (0 to 100) from a physical board if connected
* fm_temperatureSensor() - Gets the value of the temperature sensor (Cº degrees) 
* fm_lightSensor()
* fm_audioSensor()
* fm_humiditySensor()
* fm_infraredSensor()
* fm_button()
* fm_light()
* fm_digitalWrite(pin,value)
* fm_digitalRead(pin)
* fm_analogRead(pin)
* fm_buzzer(state)
* fm_servo(pin,angle)
* fm_motor_config(id, powerPin, dirPin)
* fm_motor_speed(id,speed)
* fm_motor_direction(id, dir)
* fm_say(text) - window.alert
* fm_wait(time)
* fm_potentiometer()
* fm_potentiometer()



**Code generation**

    Blockly.JavaScript['light_on'] = function(block) {
      var pin = block.getFieldValue('COLOR_PIN');
      var code = 'fm_digitalWrite('+parseInt(pin)+', true);\n';
      return code;
    };