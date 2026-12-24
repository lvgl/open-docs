```xml title="examples/widgets/keyboard/lv_example_keyboard_textarea.xml" source="https://github.com/lvgl/lvgl/blob/2d4f6d437706e2033b07379863cac0b8e07068af/examples/widgets/keyboard/lv_example_keyboard_textarea.xml"
<!--
 @title Keyboard with text area
 @brief Pair a keyboard with a textarea so typed keys land in the field.

 The keyboard's `textarea` attribute takes the name of the text area to write to. The
 text area has to be created before the keyboard, so it comes first. With several text
 areas, switch the target when another one is focused.
-->
<screen>
	<view>
		<!-- 💡 Type on the keyboard — the keys land in the text area set by `textarea`. -->
		<lv_textarea
			name="textarea"
			align="top_mid"
			y="10"
			width="90%"
			one_line="true"
			placeholder_text="Type here..."
		/>

		<lv_keyboard
			name="keyboard"
			align="bottom_mid"
			width="100%"
			height="60%"
			mode="text_lower"
			textarea="textarea"
		/>
	</view>
</screen>
```
