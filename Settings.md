***PARTIAL***

This section contains all functions relating to CP_Settings

# Table Of Contents
* [CP_Settings_Fill](#CP_Settings_Fill)
* [CP_Settings_NoFill](#CP_Settings_NoFill)
* [CP_Settings_Stroke](#CP_Settings_Stroke)
* [CP_Settings_NoStroke](#CP_Settings_NoStroke)
* [CP_Settings_StrokeWeight](#CP_Settings_StrokeWeight)
* [CP_Settings_Tint](#CP_Settings_Tint) NEW
* [CP_Settings_NoTint](#CP_Settings_NoTint) NEW
* [CP_Settings_AntiAlias](#CP_Settings_AntiAlias) NEW
* [CP_Settings_LineCapMode](#CP_Settings_LineCapMode) NEW
* [CP_Settings_LineJointMode](#CP_Settings_LineJointMode) NEW
* [CP_Settings_RectMode](#CP_Settings_RectMode)
* [CP_Settings_EllipseMode](#CP_Settings_EllipseMode)
* [CP_Settings_ImageMode](#CP_Settings_ImageMode)
* [CP_Settings_BlendMode](#CP_Settings_BlendMode)
* [CP_Settings_ImageFilterMode](#CP_Settings_ImageFilterMode)
* [CP_Settings_ImageWrapMode](#CP_Settings_ImageWrapMode)
* [CP_Settings_TextSize](#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](#CP_Settings_TextAlignment)
* [CP_Settings_Scale](#CP_Settings_Scale)
* [CP_Settings_Rotate](#CP_Settings_Rotate)
* [CP_Settings_Translate](#CP_Settings_Translate)
* [CP_Settings_ApplyMatrix](#CP_Settings_ApplyMatrix)
* [CP_Settings_ResetMatrix](#CP_Settings_ResetMatrix)
* [CP_Settings_Save](#CP_Settings_Save)
* [CP_Settings_Restore](#CP_Settings_Restore)


# CP_Settings_Fill
This function sets the color of the next drawn shape or text.

## Function
```C
void CP_Settings_Fill(CP_Color c);
```

### Parameters
* c - (CP_Color) the color of the next shape

### Return
This function does not return anything.

## Example
```C
void update() 
{
  // Create the color blue
  CP_Color myColor = CP_Color_Create(0, 0, 255, 255);

  // Set the shape color to blue
  CP_Settings_Fill(myColor);

  // Draw a rectangle at the origin
  CP_Graphics_DrawRect(0, 0, 10.0f, 10.0f);
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Settings_NoFill
This function draws the next shape without a fill color.

## Function
```C
void CP_Settings_NoFill(void);
```

### Parameters
This function has no parameters.

### Return
This function does not return anything.

## Example
```C
void update() 
{
  // Do not fill the shape
  CP_Settings_NoFill();
 
  // Draw a rectangle at the cursor position
  CP_Graphics_DrawRect(mouseX, mouseY, 10.0f, 10.0f);
}
```

## Related
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)

# CP_Settings_Stroke
This function sets the color of the stroke for the next drawn shape.

## Function
```C
void CP_Settings_Stroke(CP_Color c);
```

### Parameters
* c - (CP_Color) the color to set the stroke to

### Return
This function does not return anything.

## Example
```C
void update()
{
  // Create the color red
  CP_Color myColor = CP_Color_Create(255, 0, 0, 255);

  // Set the stroke color to red
  CP_Settings_Stroke(myColor);

  // Draw a circle at the cursor position
  CP_Graphics_DrawCircle(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 10.0f);
}
```

## Related
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)

# CP_Settings_NoStroke
This function draws the next shape without a stroke.

## Function
```C
void CP_Settings_NoStroke(void);
```

### Parameters
This function has no parameters.

### Return
This function does not return anything.

## Example
```C
void update() 
{
  // Do not draw a stroke around the next shape
  CP_Settings_NoStroke();

  // Draw a circle at the cursor position
  CP_Graphics_DrawCircle(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 10.0f);
}
```

## Related
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)

# CP_Settings_StrokeWeight
This function modifies the thickness of the next drawn shape's stroke.

## Function
```C
void CP_Settings_StrokeWeight(float weight);
```

### Parameters
* width - (float) the thickness to set the stroke to

### Return
This function does not return anything.

## Example
```C
void update() 
{
  // Sets the stroke of the next drawn shape to 1
  CP_Settings_StrokeWeight(1.0f);

  // Draw a circle at the origin
  CP_Graphics_DrawCircle(0, 0, 10.0f);
}
```

## Related
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Settings_Tint
Sets a color which will be applied to everything that is drawn on the screen.

## Function
```C
void CP_Settings_Tint(CP_Color c);
```

### Parameters
* c - (CP_Color) The color that will be overlaid on the screen.

### Return
This function does not return anything.

## Example
```C
void init()
{
  // Set the tint to partially transparent green
  CP_Settings_Tint(CP_Color_Create(0, 255, 0, 150));
  
  // Set the fill color to white
  CP_Settings_Fill(CP_Color_Create(255, 255, 255, 255));
}

void update()
{
  // Draw a white circle. It will look green because of the tint color.
  CP_Graphics_DrawCircle(200, 200, 100);
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Settings_NoTint
Removes any tint color that may have been set previously.

## Function
```C
void CP_Settings_NoTint(void);
```

### Parameters
This function has no parameters.

### Return
This function does not return anything.

## Example
```C
void init()
{
  // Set the tint to partially transparent green
  CP_Settings_Tint(CP_Color_Create(0, 255, 0, 150));
  
  // Set the fill color to white
  CP_Settings_Fill(CP_Color_Create(255, 255, 255, 255));
}

void update()
{
  // Remove the tint color when the mouse is clicked
  if (CP_Input_MouseClicked())
  {
    CP_Settings_NoTint();
  }
  
  CP_Graphics_DrawCircle(200, 200, 100);
}
```

## Related
* [CP_Settings_Tint](Settings/#CP_Settings_Tint)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Settings_AntiAlias
This function allows you to turn anti-aliasing on or off. When on, everything drawn on screen will have the edges slightly smoothed. Note: The default behavior if this function is not called is to have anti-aliasing turned on.

## Function
```C
void CP_Settings_AntiAlias(CP_BOOL antiAlias);
```

### Parameters
* antiAlias - (CP_BOOL) The TRUE or FALSE variable that sets whether anti-aliasing is on or not.

### Return
This function does not return anything.

## Example
```C
void update()
{
  // Turn anti-aliasing on when the mouse is single-clicked
  if (CP_Input_MouseClicked())
  {
    CP_Settings_AntiAlias(TRUE);
  }
  // Turn anti-aliasing off when the mouse is double-clicked
  if (CP_Input_MouseDoubleClicked())
  {
    CP_Settings_AntiAlias(FALSE);
  }
}
```

## Related
* [CP_Input_MouseClicked](Input/#CP_Input_MouseClicked)
* [CP_Input_MouseDoubleClicked](Input/#CP_Input_MouseDoubleClicked)

# CP_Settings_LineCapMode
Sets the way the end of lines will be drawn. Check [CP_LINE_CAP_MODE](Types/#CP_LINE_CAP_MODE) for options on which modes you can set. Defaults to CP_LINE_CAP_BUTT.

## Function
```C
void CP_Settings_LineCapMode(CP_LINE_CAP_MODE capMode);
```

### Parameters
* capMode - ([CP_LINE_CAP_MODE](Types/#CP_LINE_CAP_MODE)) The mode to use for drawing the end of lines.

### Return
This function does not return anything.

## Example
```C
void update()
{
  if (CP_Input_KeyTriggered(KEY_1))
  {
    CP_Settings_LineCapMode(CP_LINE_CAP_BUTT);
  }
  else if (CP_Input_KeyTriggered(KEY_2))
  {
    CP_Settings_LineCapMode(CP_LINE_CAP_ROUND);
  }
  else if (CP_Input_KeyTriggered(KEY_3))
  {
    CP_Settings_LineCapMode(CP_LINE_CAP_SQUARE);
  }
}
```

## Related
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Settings_LineJointMode
Sets the sharpness of corners when drawing shapes. Check [CP_LINE_JOINT_MODE](Types/#CP_LINE_JOINT_MODE) for options on which modes you can set. Defaults to CP_LINE_JOINT_BEVEL.

## Function
```C
void CP_Settings_LineJointMode(CP_LINE_JOINT_MODE jointMode);
```

### Parameters
* jointMode - ([CP_LINE_JOINT_MODE](Types/#CP_LINE_JOINT_MODE)) The mode to use for drawing corners.

## Example
```C
void update()
{
  if (CP_Input_KeyTriggered(KEY_1))
  {
    CP_Settings_LineJointMode(CP_LINE_JOINT_ROUND);
  }
  else if (CP_Input_KeyTriggered(KEY_2))
  {
    CP_Settings_LineJointMode(CP_LINE_JOINT_BEVEL);
  }
  else if (CP_Input_KeyTriggered(KEY_3))
  {
    CP_Settings_LineJointMode(CP_LINE_JOINT_MITER);
  }
}
```

## Related
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)

# CP_Settings_RectMode
Lets you set the way rectangles will be drawn. Check [CP_POSITION_MODE](Types/#CP_POSITION_MODE) for options on which modes you can set. Defaults to CP_POSITION_CORNER.

## Function
```C
void CP_Settings_RectMode(CP_POSITION_MODE mode);
```

### Parameters
mode - This is one of the [CP_POSITION_MODE](Types/#CP_POSITION_MODE) values.

### Return
This function does not return anything.

## Example
```C
void update() 
{
    // set the background color to gray
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // set the rectangle drawing mode to CENTER
    CP_Settings_RectMode(CP_POSITION_CENTER);

    // draw a rectangle at the center of the screen, half the size of the screen
    CP_Graphics_DrawRect(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f,
                         CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
}
```

## Related
* [CP_POSITION_MODE](Types/#CP_POSITION_MODE)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Settings_EllipseMode
Lets you set the way ellipses and circles will be drawn. Check [CP_POSITION_MODE](Types/#CP_POSITION_MODE) for options on which modes you can set. Defaults to CP_POSITION_CENTER.

## Function
```C
void CP_Settings_EllipseMode(CP_POSITION_MODE mode);
```

### Parameters
mode - This is one of the [CP_POSITION_MODE](Types/#CP_POSITION_MODE) values.

### Return
This function does not return anything.

## Example
```C
void update() 
{
    // set the background color to gray
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // set the rectangle drawing mode to CENTER
    CP_Settings_EllipseMode(CP_POSITION_CENTER);

    // draw a rectangle at the center of the screen, half the size of the screen
    CP_Graphics_DrawRect(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f,
                         CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
}
```

## Related
* [CP_POSITION_MODE](Types/#CP_POSITION_MODE)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Settings_ImageMode
Sets the mode to draw an image (similar to a rectangle) with a [CP_POSITION_MODE](Types/#CP_POSITION_MODE). Defaults to CP_POSITION_CENTER.

## Function
```C
void CP_Settings_ImageMode(CP_POSITION_MODE mode);
```

### Parameters
* mode - ([CP_POSITION_MODE](Types/#CP_POSITION_MODE)) The mode to draw images with.

### Return
This function does not return anything.

## Example
```C
CP_Image justin_face;

void init()
{
  justin_face = CP_Image_Load("./Assets/justin1.png");
  CP_Settings_ImageMode(CP_POSITION_CORNER);
}

float rotation = 0;
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
  CP_Image_DrawAdvanced(justin_face, CP_Input_GetMouseX(), CP_Input_GetMouseY(), 100, 150, 255, rotation);
  rotation++;
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_DrawAdvanced](Image/#CP_Image_DrawAdvanced)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)

# CP_Settings_BlendMode
Set the blend mode for subsequent draw calls. See [CP_BLEND_MODE](Types/#CP_BLEND_MODE) for the different blend modes you can set and use.

## Function
```C
void CP_Settings_BlendMode(CP_BLEND_MODE blendMode);
```

### Parameters
* blendMode - ([CP_BLEND_MODE](Types/#CP_BLEND_MODE)) The new blend mode to set the program to.

### Return
This function does not return anything.

## Example
```C
void update()
{
  // Toggle between two blend modes 
	if (CP_Input_KeyTriggered(KEY_1))
		CP_Settings_BlendMode(CP_BLEND_MULTIPLY);
	else if (CP_Input_KeyTriggered(KEY_2))
		CP_Settings_BlendMode(CP_BLEND_ALPHA);

	// Set the background color
	CP_Graphics_ClearBackground(CP_Color_Create(245, 240, 176, 255));

	// Draw a green circle
	CP_Settings_Fill(CP_Color_Create(102, 186, 125, 255));
	CP_Graphics_DrawCircle(100, 200, 150);

	// Draw an overlapping blue circle
	CP_Settings_Fill(CP_Color_Create(100, 150, 237, 255));
	CP_Graphics_DrawCircle(200, 200, 150);
}
```

## Related
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Settings_ImageFilterMode
Sets the type of math to be used when doing anti-aliasing. See [CP_IMAGE_FILTER_MODE](Types/#CP_IMAGE_FILTER_MODE) for the different modes you can set and use.

## Function
```C
void CP_Settings_ImageFilterMode(CP_IMAGE_FILTER_MODE filterMode);
```

### Paramters
* filterMode - ([CP_IMAGE_FILTER_MODE](Types/#CP_IMAGE_FILTER_MODE)) The mode to use when anti-aliasing.

### Return
This function does not return anything.

## Example
```C
void update()
{
  // Toggle between modes 
	if (CP_Input_KeyTriggered(KEY_1))
		CP_Settings_ImageFilterMode(CP_IMAGE_FILTER_NEAREST);
	else if (CP_Input_KeyTriggered(KEY_2))
		CP_Settings_ImageFilterMode(CP_IMAGE_FILTER_LINEAR);

	// Set the background color
	CP_Graphics_ClearBackground(CP_Color_Create(245, 240, 176, 255));

	// Draw a green circle
	CP_Settings_Fill(CP_Color_Create(102, 186, 125, 255));
	CP_Graphics_DrawCircle(100, 100, 150);
}
```

## Related
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Graphics_DrawCircle](Graphics/#CP_Graphics_DrawCircle)

# CP_Settings_ImageWrapMode
# CP_Settings_TextSize
# CP_Settings_TextAlignment
# CP_Settings_Scale
# CP_Settings_Rotate
# CP_Settings_Translate
# CP_Settings_ApplyMatrix
# CP_Settings_ResetMatrix
# CP_Settings_Save
# CP_Settings_Restore



