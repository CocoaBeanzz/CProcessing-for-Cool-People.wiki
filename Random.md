***COMPLETE***

This section contains all functions relating to CP_Random

# Table Of Contents
* [CP_Random_GetBool](#CP_Random_GetBool)
* [CP_Random_GetInt](#CP_Random_GetInt)
* [CP_Random_RangeInt](#CP_Random_RangeInt)
* [CP_Random_GetFloat](#CP_Random_GetFloat)
* [CP_Random_RangeFloat](#CP_Random_RangeFloat)
* [CP_Random_Seed](#CP_Random_Seed)
* [CP_Random_Gaussian](#CP_Random_Gaussian)
* [CP_Random_Noise](#CP_Random_Noise)
* [CP_Random_NoiseSeed](#CP_Random_NoiseSeed)

# CP_Random_GetBool
Returns a random TRUE or FALSE [CP_Bool](Types/#CP_Bool)

## Function
```C
CP_Bool CP_Random_GetBool();
```

### Parameters
This function has no parameters

### Return
* [CP_Bool](Types/#CP_Bool) - either a TRUE or FALSE [CP_Bool](Types/#CP_Bool)

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  CP_Bool bool = CP_Random_GetBool();
}
```

## Related
* [CP_Bool](Types/#CP_Bool)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_GetInt
Returns a random unsigned integer

## Function
```C
unsigned int CP_Random_GetInt();
```

### Parameters
This function has no parameters

### Return
* unsigned int - a randomly valued int

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  unsigned int random_int = CP_Random_GetInt();
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_RangeInt
Returns a random integer equal to or between the two given values

## Function
```C
int CP_Random_RangeInt(int lowerbound, int higherbound);
```

### Parameters
* lowerbound (unsigned int) - the lowerbound of the random number
* higherbound (unsigned int) - the higherbound of the random number

### Return
* unsigned int - a randomly valued unsigned int equal to or between the given bounds

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  unsigned int random_int = CP_Random_RangeInt(100, 200);
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Random_GetFloat
Returns a random float

## Function
```C
float CP_Random_GetFloat();
```

### Parameters
This function has no parameters

### Return
* float - a randomly valued float

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  float random_float = CP_Random_GetFloat();
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_RangeFloat
Returns a random float equal to or between the two given values

## Function
```C
float CP_Random_RangeFloat(float lowerbound, float higherbound);
```

### Parameters
* lowerbound (float) - the lowerbound of the random number
* higherbound (float) - the higherbound of the random number

### Return
* float - a randomly valued float equal to or between the given bounds

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  float random_float = CP_Random_RangeFloat(50.6f, 60);
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_Seed
Set the seed used for generating random numbers

## Function
```C
void CP_Random_Seed(int seed);
```

### Parameters
* seed (int) - the seed that you want to give to the random number generator

### Return
This function does not return anything

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  CP_Random_Seed(5);
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_Gaussian
Returns a normally distributed random value where the median is 0 and the standard deviation is 1. 

## Function
```C
float CP_Random_Gaussian(void);
```

### Parameters
This function does not have any parameters

### Return
* float - the randomly distributed value

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  float random_v = CP_Random_Gaussian();
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_Noise
Returns a smooth random value from 0.0 to 1.0 based on a three dimensional coordinate.

## Function
```C
float CP_Random_Noise(float x, float y, float z);
```

### Parameters
* x (float) - The x coordinate of the value
* y (float) - The y coordinate of the value
* z (float) - The z coordinate of the value

### Return
* float - the smoothly distributed value

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  float random_noise = CP_Random_Noise(.3f, .4f, .5f);
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)


# CP_Random_NoiseSeed
Returns a smooth random value from 0.0 to 1.0 based on a three dimensional coordinate.

## Function
```C
void CP_Random_NoiseSeed(int seed);
```

### Parameters
* seed (int) - The seed to use when distributing noise values

### Return
This function does not return anything

## Example
```C
void update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
  CP_Random_NoiseSeed(129);
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

