<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />

# GSoC 2019: Completing P5.py API and Improving Documentation

* Name: Arihant Parsoya
* University: Indian Institute of Technology Bombay
* Email: parsoyaarihant@gmail.com
* Portfolio: https://parsoyaarihant.github.io
* Github Username: parsoyaarihant
* Time Zone: IST (UTC +5:30)

## Project Abstract
The aim of this project is to make P5.py ready for public use by completing the APIs to make it on par with Processing and P5.js. Examples and tutorials for the modules will be added to make it more accessible to the Python community. Apart from adding new APIs, I will also focus on fixing the existing issues in P5.py and add test suit to the library which will help in keeping the library stable as it grows in the future.

## 1. Project Description
The aim of this project is to complete P5.py features and make it more accessible to Python community. Python is the perfect platform for Processing because based on my personal experience, I found that most artists are not programmers. But they are very much interested to learn to programming and want to use technology to create art. Python being simpler to learn and understand will help artists to create art without being skilled in programming compared to other programming languages. 

To expand the reach of Processing to a broader Python community through P5.py, I plan to do the following during my GSoC:
1. Add Tutorials and Examples for Reference
2. Complete the Typography module
3. Improve `Shape` Class
4. Add test suit to p5.py modules 
5. Add 3D capabilities

### 1.1 Adding Tutorials and Examples for Reference
P5.py does not have examples for APIs like P5.js. Having examples for existing APIs is really helpful for learners to quickly understand how to use the API and fix errors in their existing sketches. Hence, I will import examples from P5.js to P5.py. I believe having the same example in different languages (JavaScript and Python) will help users quickly understand how syntax varies across languages. 

The existing [tutorials](https://p5.readthedocs.io/en/latest/tutorials/index.html) for P5.js are very elaborate and useful. I will import more tutorials from the [Processing](https://processing.org/tutorials/) website which will make it easier for new users to setup and learn concepts used in Processing.

I also propose to change the template for the Sphinx theme currently used for online documentation. I would suggest for a more [cleaner theme](https://sphinx-themes.org/html/sphinx-press-theme/press/index.html) than currently used.

### 1.2 Complete the Typography module
Abhik Pal in his 2018 GSoC work, implemented initial functionalities for the `Font` class. Currently only TrueType (tff) and Bitmap fonts are supported. Due to the ineffeciency of the current `Font` class, it will be rewritten. I intend to complete Abhik's work on fonts by adding support for more font extensions i.e OpenType(otf), SVG, Web Open Type Format(woff, woff2). Apart from adding support for new font extensions, I will add support for the following APIs which are already present in p5.js:

1. `textAlign(horizAlign, [vertAlign])`: Control horizontal alignment and baseline of the text
2. `textLeading(leading)`: To set the spacing beween the the lines of text
3. `textSize(theSize)`: Control the font size
4. `textStyle(theStyle)`: Support for NORMAL, ITALIC, BOLD or BOLDITALIC text styles
5. `textWidth(theText)`: Calculate the width of `theText` string 
6. `textAscent()`: Returns the ascent of the current font at its current size
7. `textDescent()`: Returns the descent of the current font at its current size

### 1.3 Improve `Shape` class
#### 1.3.1 Add support for `beginShape()` and `beginContour()`
`beginShape()` method enables user to create complex shapes by defining the shape type and vertex types. Vertices types supported by `beginShape()` are: 
* Points
* Lines
* Triangles
* Trianglefan
* Trianglestrip

Vertex types supported by `beginShape()` are:
* vertex
* curveVertex
* quadraticVertex

##### Implementation
The following algorithm will be used to implement `beginShape()` method:
```python 
def beginShape(kind=LINES):
    # define a new variable to know which shape is going to be rendered
    shapeKind = kind 

    # store vertices to be rendered
    vertices = []
    contourVertices = []
```

As the vertices are declared after the `beginShape()` method, they are stored in `vertices` and `contourVertices` array. For example, when `vertex()` method is called: 

```python 
def vertex(x, y):
    if(isContour):
        contourVertices.append([x, y])
    else:
        vertices.append([x, y])
```

When the method `endShape()` is called, the points stored in `vertices` and `contourVertices` are rendered algorithmically depending on the `shapeKind`. This implementation is similar to the implementation of `beginShape()` in [P5.js](https://github.com/processing/p5.js/blob/master/src/core/p5.Renderer2D.js#L739).

#### 1.3.2 Support for SVGs
To support loading of SVGs, `PShapeSVG` class will be implenented by extending the already existing `PShape` class. SVG parser similar to [Processing](https://github.com/processing/processing/blob/master/core/src/processing/core/PShapeSVG.java) will be implemented, the parser will recursively parse the SVG and its groups(`<g>` tag) until primitive shapes are obtained. Then, the primitive shapes will be converted to PShape elements which can be rendered by p5. Shapes which will be supported by the parser are: 
* Path
* Rect
* Polygon
* Ellipse
* Line
* Image

#### 1.3.3 Improve Stroke methods
To implement `strokeJoin` and `strokeCap`, new subclass of `vispy.visuals.visual.CompoundVisual` needs to be created to support new vertex and fragment shaders. When rendering shape using `beginShape()`, the vertices will be rendered using the new vertex and fragment shaders. 

Pseudo code for vertex shader: 
```C
attribute vec4 color; # color for the line
in vec2 linecaps; # 
in float linejoin;
in float linewidth;

out vec4 v_color;
out vec2 v_linecaps;
out float v_linejoin;
out float v_linewidth;
//... remaining parameters

void main()
{
    v_color = color;
    v_linecaps  = linecaps;
    v_linejoin = linejoin;
    v_linewidth = linewidth;

    ... remaining code for rendering line
}
```

Pseudo code for fragment shader:
```C

float cap(float dx, float dy)
{
    // returns distance between the fragment and vertex coordinate
    float d = 0.0;
    dx = abs(dx);
    dy = abs(dy);
    d = sqrt(dx*dx+dy*dy);

    return d;
}


float join(in float t, in vec2 texcoord)
{
    // returns distance between the fragment and the intersection point
    return d;
}

in vec4 v_color;
in vec2 v_linecaps;
in float v_linejoin;
in float v_linewidth;
in vec2 v_texcoord;
//... remaining parameters

void main(){

    float t = v_linewidth/2.0; // thickness of the line

    vec2 linecaps = v_linecaps;
    vec2 dash_caps = v_dash_caps;
    float dx = v_texcoord.x;
    float dy = v_texcoord.y;

    if(rendering end vertex){
        d = cap(dx, dy);
    } else{
        d = join(d, segment);
    }

    // Distance to border
    d = d - t;
    if( d < 0.0 )
    {
        gl_FragColor = v_color;
    }
    else
    {
        // color the background color
    }
}

```

### 1.4 Create Test Suit for the Modules
As the library is increasing in code size, and will hopefully continue to grow in the future, we need to have test suit for the library to make sure new changes to the library maintain the functionalities from the API. Hence, I will add a test suit for the existing APIs which will be useful for future development of P5.py. 

Pythons `unittest` library can be used to create the test suit for P5.py. Every class in P5 can be tested by creating a subclass of `unittest.TestCase` and testing the methods of that class. The following snippet can be used to test the methods for `Color` class:

```python 
import unittest
from .color import Color

class TestColor(unittest.TestCase):
    def test_gray(self):
        self.assertEqual(Color(120, 20, 20).gray, 50.5)

    def test_alpha(self):
        self.assertEqual(Color(120, 20, 20).alpha, 255)

if __name__ == '__main__':
    unittest.main()
```

Similar tests can be added for remaining classes to test class methods. I will add test suit for all the existing modules and new modules which will be implemented during the project.

### 1.5 Adding 3D Capabilities
One of the major features in Processing is the ability to draw sketches in 3D. Adding 3D rendering capabilities to P5.py will give a huge boost in the features offered by P5.py. It is not possible to fully implement 3D support in the course of this GSoC. However, I hope to add the primitive 3D support which can be further improved in the future. A new renderer will be created for rendering 3D objects which can support 3D transformations and lighting models.

To support 3D rendering, a new renderer will be created `renderer3D.py` which will include methods for rendering shapes in 3D. The core algorihms for most modules will remain same, i.e. the algorithms used for generating curves/shapes from vertex data. Only, the renderer for those methods will change. I will add support for the following features in P5.py:
* Add support for 3D transformation functions and camera.
* Support for 3D primitives such as `plane`, `box`, `sphere`, etc.
* Support for lighting and different lighting models. This includes implementation of `Ambient Light`, `Directional Light` and `Point Light` sources. 

## 2. Development Process
### 2.1 Development Timeline
My college exams will complete by May 2. I intend to use the Community Bonding period to finalize the APIs I have proposed, and get the mentors to feedback on my proposal. I will start working during the community bonding period to get a head start in my work. 

I have planned the project to work parallel on documentation (i.e. adding tutorials and examples) and programming implementation. I hope to finish the proposed work a week early. I will use the spare weeks to fix existing bugs which are posted on github and 

**Community Bonding Period**
* Complete Typorgraphy module
* Add examples for `Environment` and `Typography` module

**Week 1**
* Add examples for `Shape` module
* Improve `PShape` class to support `beginShape()`, `endShape()`, `beginContour()` and `endContour()` methods. 

**Week 2**
* Add examples for `Input/Output` module
* Add support for `strokeWeight`, `strokeJoin` and `strokeCap` methods in `PShape` class.

**Week 3**
* Add examples for `Transform` module
* Add support for SVGs in `PShape` class

**Week 4**
* Add examples for `Color` module
* Continue working to add support for SVGs in `PShape` class

**Week 5**
* Add examples for `Image` module
* Implement 3D renderer

**Week 6**
* Import tutorials [`Interactivity`](https://processing.org/tutorials/interactivity/) and [`Coordinate System and Shapes`](https://processing.org/tutorials/drawing) from Processing
* Continue working on 3D renderer

**Week 7**
* Import tutorials [`Typography`](https://processing.org/tutorials/typography) and [`Strings and Drawing Text`](https://processing.org/tutorials/text) from Processing
* Setup the test suit in P5.py
* Add test suit for `Environment` and `Shape` modules.
* Implementing 3D transformation functions and camera

**Week 8**
* Import tutorials [`Arrays`](https://processing.org/tutorials/arrays) and [`Images and Pixels`](https://processing.org/tutorials/pixels) from Processing
* Add test suit for `Input/Output` , `Transform` and `Color` modules
* Implement 3D primitive shapes (plane, box, sphere) and curves (bezier and cubic curve in 3D)

**Week 9**
* Import tutorials [`Curves`](https://processing.org/tutorials/curves) and [`2D Transformations`](https://processing.org/tutorials/transform2d) from Processing
* Add test suit for `Image`, `Typography` and `3D` module
* Implement different lighting models and light sources in 3D renderer

**Week 10**
* Import tutorials [`PShape`](https://processing.org/tutorials/pshape) and [`Data`](https://processing.org/tutorials/data) from Processing
* Bug Fixing Period: Work on possible bugs associated with the new implementations and the ones already posted on github repository

**Week 11**
* Import tutorials [`Trigonometry Primer`](https://processing.org/tutorials/trig) and [`Render Techniques`](https://processing.org/tutorials/rendering) from Processing
* Bug Fixing Period: Work on possible bugs associated with the new implementations and the ones already posted on github repository

**Week 12**
* Bug Fixing Period: Work on possible bugs associated with the new implementations and the ones already posted on github repository
* Import tutorials [`Two-Dimensional Arrays`](https://processing.org/tutorials/2darray), [`Sound`](https://processing.org/tutorials/sound), [`Network`](https://processing.org/tutorials/network) and [`Print`](https://processing.org/tutorials/print) from Processing.

## 3. More about you
I am Arihant Prasoya, an undergraduate student at the Indian Institute of Technology Bombay (IIT Bombay). My primary interest lies in Human Computer Interaction (HCI) and Data Visualization. My interest in the field began while working at [Info Design Lab](https://info-design-lab.github.io) at IIT Bombay where we work on data visualization research projects. I like the process of how interaction can be used to add more depth to the visualization by providing more information through interactivity. I have been working in the field for 3 years and want to continue working in the field as a researcher. In the future, I want to become a full-time researcher in HCI.

I began using processing in 2015 when I was a newbie to programming. I learned Processing by going through [*Processing: A Programming Handbook for Visual Designers and Artists*](https://www.amazon.com/Processing-Programming-Handbook-Designers-Artists/dp/026202828X/ref=sr_1_6?s=books&ie=UTF8&qid=1406934187&sr=1-6&keywords=processing) book. Since then, I did several short projects on Processing. I have use P5.js to create interactive visualizations in my data storytelling projects. I have always been interested in Computer Graphics since I started working on Processing as a young programmer. Pursuing my interest in graphics, I took a Computer Graphics course during college where I learned basic primitives of graphics and animation. The [course](https://www.cse.iitb.ac.in/~paragc/teaching/2018/cs475/) helped me get a good understanding of the subject through [assignments](https://github.com/parsoyaarihant/CS475-Assignment-3).

### 3.1 Contribution History
I have been an active contributor to open source projects over the past 3 years. I am a member of SymPy organization, an open source  python library for symbolic mathematical applications. I successfully completed my Google Summer of Code 2017 internship under SymPy. My GSoC project was to implement rule-based integration algorithms in SymPy which are based on pattern matching of mathematical expressions and are significantly faster than generic algorithms. My project was continued in the consecutive Google Summer of Code in 2018, where I successfully mentored two student projects. for SymPy organization. 

I began contributing to P5.js organization in 2016 where I planned to participate in 2016 GSoC under Processing organization. I contributed to P5.js 3D mode where I implemented curves (Bezier and Spline) in 3D mode. Unfortunately, Processing organization wasn’t selected for GSoC that year and I started focusing on other organization for GSoC.

Here is the list of my contributions:
#### 3.1.1 Contribution to P5.py
* **[Merged]** `Raise ValueError when Magnitude of Vector is 0 ` [#38](https://github.com/p5py/p5/pull/38) This PR fixed the bug [#37](https://github.com/p5py/p5/issues/37) which raised `ValueError` when vector of magnitute `0` is normalized.
* **[Closed]** `Removed pyglet.window.get_platform()`[#35](https://github.com/p5py/p5/pull/35) Solves issues in Mac machines. There appears to be some issues in Linux machines, with help from other users in the community, I believe this issue can be fixed. I thing we need to get help from pyglet community regarding pyglet in out library since the existing pyglet documentation is not updated and we might be at risk of using wrong API which might be completely get removed in the future.
* **[Merged]**`Replaced @ with np.dot()` [#22](https://github.com/p5py/p5/pull/22) Replaced all `@` operators with `np.dot` to make the code compatible with Python <3.5
* **[Merged]**`Set range limit on mouse_x and mouse_y values`[#17](https://github.com/p5py/p5/pull/17) This PR fixed bug [#16](https://github.com/p5py/p5/issues/16) where the Pyglet window returns the cursor values which lies outside the sketch.

#### 3.1.2 Contributions to P5.js
* **[Merged]** `Implemented curves` [#1213](https://github.com/processing/p5.js/pull/1213) Implemented Catmull–Rom spline as `curve(x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4)` in P5.js 3D mode.
* **[Merged]** `Implemented bezier from updated webgl-geometry refractor` [#1211](https://github.com/processing/p5.js/pull/1211) Implemented `bezier(x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4)` functionality in P5.js 3D mode.
* **[Closed]**`Issue #906 - mixing vertex() and curveVertex()` [#1185](https://github.com/processing/p5.js/pull/1185) An attempt to resolve issue [#906](https://github.com/processing/p5.js/issues/906) where all vertices are converted to `curvedVertex` when `curvedVertex` is used along with `vertex` in `beginShape()`

### 3.2 Notes
Having completed my GSoC under The Python Foundation, I am well versed with Python libraries structure and I am confident with my skills to undertake this project. The work I will do in this project will help in the development of several P5.py modules in the future. I wish to be closely involved in the development of this library after the completion of the project. I will actively fix issues which are associated with this project and implement new features to the library. The work I will do during my GSoC will help expand the reach of Processing via the Python community and empower creatives through the capabilities which P5.py provides.

## References
* [P5.py API progress sheet](https://docs.google.com/spreadsheets/d/1kFdCCZfsZJ1BB84zwK0Q4CP2GZavBVxGdVjhQUG5Hpw/edit#gid=1305185601)
* [Abhik Pal's GSoC 2018 Work Report Report](https://p5.readthedocs.io/en/latest/releasenotes/0.5.0.html)
* [Abhik Pal's GSoC 2017 Work Report Report](https://abhikpal.github.io/blog/2017/08/27/p5-google-summer-of-code-progress-report)

<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />
<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />