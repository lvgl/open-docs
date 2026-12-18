```xml title="examples/widgets/spinbox/lv_example_spinbox_value.xml" source="https://github.com/lvgl/lvgl/blob/0e7f96a7fdee996827def88d5c4c7dab92905703/examples/widgets/spinbox/lv_example_spinbox_value.xml"
<!--
 @title Spinbox value, range, and step
 @brief Pin the initial value, clamp it to a numeric range, and set the per-step delta.

 `value` is the starting number shown in the spinbox. `min_value`/`max_value`
 clamp every adjustment — pressing the increment past the maximum stays at
 the maximum. `step` is how much each key/press changes the value. With
 `rollover="false"` (the default) the value sticks at the bounds; see
 `spinbox_rollover` for the wraparound variant.
-->
<screen>
	<view>
		<!-- 💡 Edit `step` to 5 or 10; each press changes the value by that much until a bound is hit. -->
		<lv_label name="label" text="Use the arrow keys to change the value" align="center" y="-50" />

		<lv_spinbox
			name="spinbox"
			width="160"
			digit_count="3"
			value="25"
			min_value="0"
			max_value="100"
			step="3"
			align="center"
		/>
	</view>
</screen>
```
