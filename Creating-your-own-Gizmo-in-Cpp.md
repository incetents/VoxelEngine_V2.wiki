One of my favorite UI elements of middleware game engines, such as Unity and Unreal, is their Gizmo system. 

This project helps create seamless control of an entity's transformation in a designer-friendly fashion.

I challenged myself to re-create the core components of a gizmo control (will call it just gizmo from now on) with my own C++ OpenGL graphics engine.

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66729959-7a4ef280-ee1c-11e9-8d7b-b97a449fc90b.png">
</p>

In this wiki article, I'm going to break down how I managed to recreate all the parts of gizmo in detailed steps and how I implemented it into my own engine. For simplicity, I'm going to use abstract C++ code that loosely resembles the one I used to help clarify my instructions. Feel free to follow along or read at your own leisure.

Note: _I'm going to assume that you have at least a base understanding of how Vectors, Matrices, Render Passes, and Textures work in Graphics Engines. Or else this guide would become quite lengthy._
***

**Part 0. Setup:**

Before we go ahead and directly start implementing the gizmo, we are going to want to make sure that we have some information about our entity that we are going to use.

1. The world position of the gizmo. _This doesn't have to be the exact position of the entity, just whenever you want it to be displayed._

2. The gizmo's forward, right, and up vectors. _These can be extracted directly from a rotation matrix._
	
3. The gizmo's model matrix. _This will be its final transformation when being displaying._


```cpp
class Gizmo
{
public:
	// Data
	Matrix4x4 modelMatrix; 	// Final transform of the gizmo
	Vector3 right; 			// its X axis
	Vector3 up; 			// its Y axis
	Vector3 forward; 		// its Z axis
	Vector3 worldPosition; 	// Gizmo's position in world space
	float size; 			// For scaling the entire gizmo
};
```

Since modifying the transform/model matrix of entities with a gizmo can be somewhat unprecise; It's usually good to store a copy of each entity's transformation data when a user selects the gizmo. You can also limit the copying to the bare minimum, e.g. the translation component only needs the world positions.
This is also useful for giving a convenient way of cancelling the gizmo and returning all entities back to their original transformation state.

```cpp
class Gizmo
{
public:
	// Data
	// [...]
	
	// Backup Data
	vector<Vector3> backupPositions;
	vector<Vector3> backupScales;
};
```

Additionally, there are two pivot modes that can be used to affect the Gizmo.
1. Local Pivot: The gizmo can rotate along with the rotation matrix.
2. World Pivot: The gizmo stays aligned to the world axis. You can replace the rotation matrix with an identity matrix here to simplify things a bit more.

```cpp
enum class PivotMode
{
	LOCAL,
	WORLD
};

class Gizmo
{
public:
	// Data
	// [...]
	
	// Backup Data
	// [...]
	
	// Pivot mode
	PivotMode m_pivot = PivotMode::LOCAL;
};
```

Since you may want to allow users to select more than one entity, you may want to force the gizmo into the world pivot when more than one entity is selected. This is because the gizmo can only copy the rotation matrix of one entity at a time.
Alternatively, you can just use the rotation matrix of the first or last selected entity instead.

As a final note, you'll probably want to have the gizmo's position be one of two options.
1. Copy the world position of the first/last selected entity.
2. Average the world position of all selected entity.
This one is simply based on preference.

```cpp
{
	static Gizmo _gizmo;
	
	// Always use world position of last selected entity
	_gizmo.worldPosition = SelectedEntities[SelectedEntities.size() - 1].getWorldPosition(); 
}
```

And here is how we should be populating our gizmo data

```cpp
// Updating Data
{
	// Rotation matrix of last selected entity
	const Matrix3x3& rotationMatrix = SelectedEntities[SelectedEntities.size() - 1].getRotationMatrix();

	_gizmo.right = rotationMatrix.getColumn(0);
	_gizmo.up = rotationMatrix.getColumn(1);
	_gizmo.forward = rotationMatrix.getColumn(2);

	// Constructing a Matrix4x4 from a Matrix3x3 and a vector as its last column 
	_gizmo.modelMatrix = Matrix4x4(RotationMatrix, gizmo.worldPosition);
	
	// Up to your discretion // Perhaps distance to camera?
	_gizmo.size = ???
}
```

Note: Make sure you also have access to the following:
* Input.mouseX -> horizontal mouse position from 0 to ScreenWidth
* Input.mouseY -> vertical mouse position from 0 to ScreenHeight [Might need to flipped]
* Camera's ViewProjection Matrix and the inverse of the ViewProjection Matrix

***

**Part 1. Appearance:**

During the rendering of the gizmo, you'll want to split it into 2 draw passes. The first pass is to display it normally to your screen, and the second pass will render its color ID into its own texture.

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66729992-bd10ca80-ee1c-11e9-9d6c-3ef514176e4f.png">
</p>

<p align="center"><i>
Notice: colors exaggerated for visual effect
</i></p>

You can generate a color ID quite easily, by converting an unsigned integer into four unsigned characters, and then dividing each character by 255. Make sure each part of the gizmo that is selectable has its own seperate mesh so that you can assign each one a unique color ID.

```cpp
void uint_to_uchars(
	uint32_t input,
	unsigned char& output1, unsigned char& output2, unsigned char& output3, unsigned char& output4)
{
	output1 = (input) & 0xFF;
	output2 = (input >> 8) & 0xFF;
	output3 = (input >> 16) & 0xFF;
	output4 = (input >> 24) & 0xFF;
}

Color4F uint_to_color4(uint32_t input)
{
	unsigned char cx, cy, cz, cw;
	uint_to_uchars(input, cx, cy, cz, cw);
	return Color4F(
		static_cast<float>(cx) / 255.0f,
		static_cast<float>(cy) / 255.0f,
		static_cast<float>(cz) / 255.0f,
		static_cast<float>(cw) / 255.0f
	);
}

void RenderGizmoIDs()
{
	colorIDFBO->bind(); // An FBO for rendering to the colorIDTexture
	
	// Clear Depth to zero and Color to black
	glClearColor(0,0,0,0);
	glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
	
	colorIDShader->enable();
	colorIDShader->setUniformMatrix4("modelMatrix", gizmo.modelMatrix);
	colorIDShader->setUniformMatrix4("ViewProjection", Camera.getViewProjection());
	
	// X-axis Mesh
	colorIDShader->setUniform4f("colorID", uint_to_color4(1)); // ID = 1
	GizmoMesh[0]->Draw();
	
	// Y-axis Mesh
	colorIDShader->setUniform4f("colorID", uint_to_color4(2)); // ID = 2
	GizmoMesh[1]->Draw();
	
	// etc..
	
	colorIDShader->disable();
	
	colorIDFBO->unbind(); // Unbind the fbo
}
```
Reference Link:  https://stackoverflow.com/questions/3784263/converting-an-int-into-a-4-byte-char-array-c
_For all intents and purposes, Color4F is effectively the same as a Vector4._

Notice that I started the ID's at 1 instead of 0. This is because 0 should count as clicking outside of the gizmo. That way we have an easy way to test if the gizmo has been unselected.

The shader for outputting the color ID is quite simple:

```glsl
// Vertex Shader [colorIDShader]
layout (location = 0) in vec3 m_position;

uniform mat4 ViewProjection;
uniform mat4 modelMatrix;

void main()
{
	gl_Position = ViewProjection * modelMatrix * vec4(m_position,1);
}

// Fragment Shader [colorIDShader]
layout (location = 0) out vec4 output1;

uniform vec4 colorID;

void main()
{
	output1 = colorID;
}
```

Once you have finished rendering all the meshes into a texture. You can figure out which entity the mouse is highlighting by:
1. Sample the pixel at the mouse location on the ColorID texture.
2. Convert the pixel colors back into an unsigned int.
3. Interpreting the unsigned int as an ID and figure out which mesh was selected.

```cpp
uint32_t uchars_to_uint(unsigned char* inputs)
{
	uint32_t output;

	output = output << 8 | static_cast<unsigned char>(inputs[3]);
	output = output << 8 | static_cast<unsigned char>(inputs[2]);
	output = output << 8 | static_cast<unsigned char>(inputs[1]);
	output = output << 8 | static_cast<unsigned char>(inputs[0]);

	return output;
}

uint32_t AcquireID()
{
	// Read pixels from texture that the colorID pass has rendered to.
	unsigned char* pixelData = colorIDTexture.readPixels(Input.mouseX, Input.mouseY);
	
	// Convert pixel RGBA back to an unsigned int.
	return uchars_to_uint(pixelData);
}

void GizmoUpdate()
{
	uint32_t selectedGizmoPart = AcquireID();
	if(selectedGizmoPart == 0)
		// Nothing selected
	else if(selectedGizmoPart == 1)
		// Translation X-axis selected
	else if(selectedGizmoPart == 2)
		// Translation Y-axis selected
	else if(selectedGizmoPart == 3)
		// Translation Z-axis selected
		
	// etc...
}
```
Reference Link:  https://stackoverflow.com/questions/26196313/4-chars-to-int-in-c?rq=1

It's also important to have each mesh's origin be the center of the gizmo, this is to guarantee consistency when rotating/scaling the gizmo. This also has the added benefit of allowing you to render all the gizmo parts with the same model matrix.

```cpp
void RenderGizmo()
{
	Myshader->enable();
	Myshader->setUniformMatrix4("modelMatrix", gizmo.modelMatrix);
	
	GizmoMesh[0]->Draw();
	GizmoMesh[1]->Draw();
	GizmoMesh[2]->Draw();
	// etc...
	
	Myshader->disable();
}
```
	
***

**Part 2a. Translation Axis**

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66730083-563fe100-ee1d-11e9-98ba-2d88e3316b19.gif">
</p>

To create the illusion of a user dragging the gizmo, you will want to move all selected entities in the same direction that axis is aiming.
A naive solution, I attempted, was to convert the axis into screenspace and approximate the movement from there. While you could do something like that, the lack of accuracy might make the gizmo and mouse movement unalign, which is not what we want.

A much better solution is to cast a ray from the mouse into world space and then look at how that ray compares to the selected gizmo's axis. Using this method with some math formulas, we can accurately find out the exact position in world space that the user has selected.

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66730116-81c2cb80-ee1d-11e9-9a3b-a5275c3a191e.png">
</p>

Firstly, let's setup all our relevant data.

```cpp
struct Ray
{
	Vector3 origin;
	Vector3 direction;
	float t; // distance before intersection
};

// Intersection Logic Setup
{
	Ray CameraRay;
	CameraRay.origin = CameraPosition;
	CameraRay.direction = ???;
	CameraRay.t = ???;
	
	Ray AxisRay;
	AxisRay.origin = gizmo.worldPosition;
	AxisRay.direction = gizmo.right; // gizmo.right for X-axis, gizmo.up for Y-axis, gizmo.forward for Z-axis
	AxisRay.t = ???;
}
```

We can figure out the Camera Ray direction by projecting the mouse coordinates of our screen into world space

```cpp
Vector3 GetCameraRayDirection()
{
	// View Projection Inverse
	Matrix4x4 CameraViewProjectionInverse = Matrix4x4(CameraProjection * CameraView).Inverse();

	// End of ray
	Vector4 RayEnd = CameraViewProjectionInverse * Vector4(Input.mouseX / ScreenWidth, Input.mouseY / ScreenHeight, 1, 1);
	
	// Divide all values by its W
	EndPoint.w = 1.0f / EndPoint.w;
	EndPoint.x *= EndPoint.w;
	EndPoint.y *= EndPoint.w;
	EndPoint.z *= EndPoint.w;
	
	// Create Direction from CamerasPosition to EndPoint
	return (Vector3(EndPoint) - CameraWorldPosition).Normalize();
}

// [...]

{
	CameraRay.direction = GetCameraRayDirection();
}
```
Reference Link: https://stackoverflow.com/questions/7692988/opengl-math-projecting-screen-space-to-world-space-coords

Now that we have all of our ray data setup, we can figure out the shortest distance between the camera ray and the axis direction using this formula.

```cpp
float closest_distance_between_lines(Ray& l1, Ray& l2)
{
    const Vec3f dp = l2.origin - l1.origin;
    const float v12 = dot(l1.direction, l1.direction);
    const float v22 = dot(l2.direction, l2.direction);
    const float v1v2 = dot(l1.direction, l2.direction);

    const float det = v1v2 * v1v2 - v12 * v22;

    if (std::abs(det) > FLT_MIN)
    {
        const float inv_det = 1.f / det;

        const float dpv1 = dot(dp, l1.direction);
        const float dpv2 = dot(dp, l2.direction);

        l1.t = inv_det * (v22 * dpv1 - v1v2 * dpv2);
        l2.t = inv_det * (v1v2 * dpv1 - v12 * dpv2);

        return norm(dp + l2.direction * l2.t - l1.direction * l1.t);
    }
    else
    {
        const Vec3f a = cross(dp, l1.direction);
        return std::sqrt(dot(a, a) / v12);
    }
}
```
Reference Link: https://nelari.us/post/gizmos/

The closest distance between the two rays isn't really important unless you are trying to grab a rendered line. In our case, we're rendering triangle meshes for our selection with the colorID, so we don't have to worry about that.

The value we really want is the ray's distance [t value] from the intersection. This will tell us how far the rays have travelled before reaching the point where both lines intersected or are at their closest. We can use this t value in conjunction with our gizmo position and Axis direction to figure out where the hit point is.

```cpp
{
	closest_distance_between_lines(AxisRay, CameraRay);

	Vector3 HitPoint = AxisRay.origin + AxisRay.direction * AxisRay.t;
}
```

Now all that's left is to move every entity based on how much the hit point changes from the initial click to the mouse dragged position.

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66730127-98692280-ee1d-11e9-8981-ecf4028bd900.png">
</p>

```cpp
float dragStart;

// On Click
{
	closest_distance_between_lines(AxisRay, CameraRay);

	dragStart = AxisRay.t;
}
// On Update
{
	closest_distance_between_lines(AxisRay, CameraRay);

	float dragAmount = AxisRay.t - dragStart;

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		selectedEntities[i].setWorldPosition(gizmo.backupPositions[i] + AxisRay.direction * dragAmount);
	}
}
```

And with that, you are done with the translation axis segment.

As an additional note, if you're wondering why I'm using the term WorldPosition instead of Position, this is because I'm accounting for Parent/Child hierarchies that can affect the position of a given entity. If an entity has no parent, it can simply set its position normally. If it does have a parent, you have to offset the new position by the inverse of its parents model matrix to get the correct value.

```cpp
void Transform::setWorldPosition(const Vector3& newPosition)
{
	if(parent == nullptr)
		m_position = newPosition;
	else
	{
		// Reverse the transformations of the parents on the new position
		m_position = parent->GetModelMatrix().Inverse() * newPosition;
	}	
}
```

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66730160-dbc39100-ee1d-11e9-896a-b8a9ce488e3a.gif">
</p>

***

**Part 2b. Translation Planes**

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66775345-b40e1080-ee91-11e9-9c30-2d0af9dbba3c.gif">
</p>

The plane part of the translation component will move our entities along an abstract plane based on its current position and orientation. This is somewhat similar to moving along 2 axis at once.

A naive approach would be to simply apply two directions at the same time based on the previous axis movement we created and call it a day.
However, this method of approximation gives us wildly strange results that are not accurate to the mouse movement. It's very important that the gizmo behaves in a way where the user feels like they can accurately control the gizmo.

The better solution is to use ray-to-plane intersection. If we treat the component plane as infinitely long, we can pinpoint where the mouse will hit this plane. Then based on the change in mouse position we can figure out the change in world position. A good way to think about this is as if we were sliding the entities across the infinitely long plane.

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66776605-c473ba80-ee94-11e9-89d6-0f3ef2ab0ee4.png">
</p>

First, let's create a plane struct, this will hold the direction/normal of the plane and how far the plane is from the center.

```cpp
struct Plane
{
	Vector3 m_normal;
	float	m_distance;
};
```

Now, let's set up the intersection logic and see what data we're missing. 

```cpp

struct RayHit
{
	Vector3 m_location;
	float	m_distance;
	bool	m_missed;
};

RayHit Intersection(const Ray& _ray, const Plane& _plane)
{
	RayHit		hit;
	Vector3		plane_origin =	_plane.m_normal * _plane.m_distance;
	float		denom =		_plane.m_normal.Dot(_ray.m_direction);
	if (fabs(denom) > 1e-6)
	{
		hit.m_distance = _plane.m_normal.Dot(plane_origin - _ray.m_origin) / denom;
		hit.m_location = _ray.m_origin + _ray.m_direction * hit.m_distance;
		hit.m_missed = false;
	}
	else
	{
		hit.m_distance = 0.0f;
		hit.m_location = Vector3::ZERO;
		hit.m_missed = true;
	}

	return hit;
}
```
Reference Link: https://www.scratchapixel.com/lessons/3d-basic-rendering/minimal-ray-tracer-rendering-simple-shapes/ray-plane-and-ray-disk-intersection

```cpp
Vector3 HitPlaneLocation()
{
	// Create plane from axis direction
	Plane p;
	p.m_normal = AxisRay.direction;
	p.m_distance = ???
	
	// Camera Ray hitting plane
	Rayhit hit = Intersection(CameraRay, p);
	
	// Hit position
	return hit.m_location;
}
```

The distance value of the plane accounts for the closest point of the plane to the origin, not just any point on the plane. Luckily for us, we know that the shortest distance from the origin to the plane has to take the same direction as its normal. This means that we can take any point on the plane and project it ont its normal to get the correct distance.

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66777662-81671680-ee97-11e9-9aeb-9e29905993a2.png">
</p>

And to simplify matters even more, we know that the center of our gizmo is going to always be connected all of our planes.

```cpp
Vector3 HitPlaneLocation()
{
	// Create plane from axis direction
	Plane p;
	p.m_normal = AxisRay.direction;
	p.m_distance = AxisRay.position.ProjectLength(AxisRay.direction);
	
	// [...]
}
```

Now all that's left is to check the difference between the HitPlaneLocation from the initial click and the dragging position of the mouse.

```cpp
Vector3 planeHitStart;

// On Click
{
	planeHitStart = HitPlaneLocation();
	
	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		gizmo.backupPositions[i] = selectedEntities[i].getworldposition();
	}
}
// On Update
{
	Vector3 ChangeInPosition = (HitPlaneLocation() - planeHitStart);

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		selectedEntities[i].setWorldPosition(gizmo.backupPositions[i] + ChangeInPosition);
	}
}
```
	
***
	
**Part 2c. Center**

Based on Unity's Gizmo, I wanted to also give an additional drag feature for the center node of the gizmo. This should give the illusion of freeform movement.

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66778038-93958480-ee98-11e9-8f3a-9389c481a596.gif">
</p>

It's not quite obvious at first, but the drag method involves moving the gizmo with a plane that is aiming directly at the camera.
In order to achieve this effect, all we have to do is re-use the code from the Plane dragging logic and just set the plane normal to be the Camera's forward direction.

```cpp
{
	// Create plane from the gizmo facing towards the camera.
	Plane p;
	p.m_normal = Camera.forward;
	p.m_distance = AxisRay.position.ProjectLength(Camera.forward);
}
```

Note: depending on how your math is setup, the camera's forward can actually be facing in reverse [behind the camera]. Since we're only really interested in movement from the Camera's up/right vector, being backwards or forwards does not change anything here.

***

**Part 3a. Scale Axis**

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66778766-aad57180-ee9a-11e9-9d43-0713b1b9e930.gif">
</p>

The scale component is going to use a similar setup to the translation axis component except with a few key changes. The first noticeable one is that only the tips of the gizmo will be moving as the scaling occurs. Secondly, the drag amount will be affected by its existing size. Large entities will scale faster, small ones will scale slower.

First let's copy the translation component from before except we'll store the entities scaling instead of their positions.

```cpp
float dragStart;

// On Click
{
	closest_distance_between_lines(AxisRay, CameraRay);

	dragStart = AxisRay.t;
	
	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		gizmo.backupScales[i] = selectedEntities[i].getScale();
	}
}
// On Update
{
	closest_distance_between_lines(AxisRay, CameraRay);

	float dragAmount = AxisRay.t - dragStart;

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		// Scale Entity ???
	}
}
```

Now we need to scale all the selected entities by the drag amount.
However, there's an important gotcha right here. Since the starting drag amount is 0, this would mean that all entities would scale by 0 before we even move. We want the initial scaling amount to be 1 so that no scaling occurs when the user doesn't move the mouse.

```cpp
// On Update
{
	// [...]

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		if(XaxisSelected)
			selectedEntities[i].setScaleX(gizmo.backupScales[i].x * (dragAmount + 1.0f));
			
		else if(YaxisSelected)
			selectedEntities[i].setScaleY(gizmo.backupScales[i].y * (dragAmount + 1.0f));
			
		else if(ZaxisSelected)
			selectedEntities[i].setScaleZ(gizmo.backupScales[i].z * (dragAmount + 1.0f));
	}
}
```

Currently since the gizmo's axis is always one unit away from its center, the distance you drag from one of its edges to its center will always be one unit long. However, if your entire gizmo gets scaled for whatever reason, this distance will no longer be accurate. This can be easily fixed by dividing the drag amount by its custom size.

```cpp
// [...]

selectedEntities[i].setscaleX(gizmo.backupScales[i] * (dragAmount / gizmo.scale + 1.0f));

// [...]
```

Even though the entity doesn't move by scaling, if you are selecting multiple entities and a parent gets scaled too, the children will most likely end up moving too. This is an unwanted side effect and can easily be avoided by only updating the gizmo position on the users initial click. But since we still want it to move during the translation component, we'll also need a secondary check.

```cpp
{
	static Gizmo _gizmo;
	
	if(!Input.LeftMouseDown() || _gizmo.IsTranslation()) 
	{
		// Always use world position of last selected entity
		_gizmo.worldPosition = SelectedEntities[SelectedEntities.size() - 1].GetWorldPosition(); 
	}
}
```

Additionally, even though we don't want the gizmo itself to move, we still want the cubes [tips of gizmo] to extrude in the direction that we're grabbing. This is quite tricky since all our current meshes for the gizmo use the same model matrix.
The best solution I have found is to use a modified model matrix for any of the cubes when they are in use.
Each new model matrix takes the gizmo's matrix and multiplies with a translation matrix based on how far the user is dragging in that direction.

```cpp
// On Update
{
	Matrix4x4 XaxisModelMatrix = gizmo.modelMatrix * Matrix4x4::Translation(Vector3(dragAmount / gizmo.scale,0,0));
	
	Matrix4x4 YaxisModelMatrix = gizmo.modelMatrix * Matrix4x4::Translation(Vector3(0,dragAmount / gizmo.scale,0));
	
	Matrix4x4 ZaxisModelMatrix = gizmo.modelMatrix * Matrix4x4::Translation(Vector3(0,0,dragAmount / gizmo.scale));
}
```

And now all that's left is to use the newly improved model matrices during the render call

```cpp
{
	Myshader->enable();
	
	// RENDER SCALE PIECES
	
	// Center Piece
	Myshader->setUniformMatrix4(gizmo.modelMatrix);
	GizmoMesh[0]->Draw();
	
	// Scale Component X-axis Piece
	Myshader->setUniformMatrix4(XaxisModelMatrix);
	GizmoMesh[1]->Draw();
	
	// Scale Component Y-axis Piece
	Myshader->setUniformMatrix4(YaxisModelMatrix);
	GizmoMesh[2]->Draw();
	
	// Scale Component Z-axis Piece
	Myshader->setUniformMatrix4(ZaxisModelMatrix);
	GizmoMesh[3]->Draw();
	
	Myshader->disable();
}
```

***

**Part 3b. Scale All**

This component will be by far the easiest to implement.
If you look at how the global scaling is done in Unity/Unreal, you'll notice that it scales upwards when you move the mouse up or right, and will scale downwards in the other direction. This requires only looking at the change in mouse position as the user is dragging.
We can additionally normalize the mouse coordinates to the [-1,+1] range in order to add some ease to the scaling.

```cpp
Vector2 MouseStart;

// On Click
{
	// Read mouse position, mapped to [-1,+1] range.
	MouseStart = Vector2(Input.mouseX / ScreenWidth, Input.mouseY / ScreenHeight);
}
// On Update
{
	Vector2 CurrentMouse = Vector2(Input.mouseX / ScreenWidth, Input.mouseY / ScreenHeight);
	Vector2 MouseChange = CurrentMouse - MouseStart;
	
	float dragAmount = MouseChange.x + MouseChange.y + 1.0f; // +1.0f since the default scale needs start at one.

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		selectedEntities[i].setScale(gizmo.backupScales[i] * dragAmount);
	}
}
```

There's a lot of room here to make the global scale more interesting. You could multiply the drag amount based on the average size of the entity, or perhaps based on how far the gizmo is away from the camera. The fine tuning is up to you. 

***
	
**Part 4. Rotation**

The rotation system will borrow from the translation plane dragging but with a twist. We're going to rotate our entity around the given plane like a clock instead of just checking if the mouse moves left or right.

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66780171-2be23800-ee9e-11e9-92e3-408d555ee5a6.gif">
</p>

Firstly let's copy our plane/ray intersection logic from earlier. We'll also forgo storing the rotation data and stick with modifying the final values. This is primarily because we don't need to be quite as accurate while rotating. Also, I am aware that the final mesh shape looks like a doughnut and not a plane, but the same logic will still hold true.

```cpp
// On Click
{
	Vector3 planeHitStart = HitPlaneLocation();
}
// On Update
{
	Vector3 planeHitEnd = HitPlaneLocation();

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		// Rotate Entity ??? 
	}
}
```

Once we have selected our points for the entity, we'll want to turn them into direction vectors by subtracting the center of the gizmo. This way we'll be able to tell the angle of change as the user is rotating around the plane.

```cpp
Vector3 Direction1;

float GetAngleRadians(const Vector3& v1, const Vector3& v2)
{
	return acosf(Dot(v1, v2) / (v1.Length() * v2.Length()));
}

// On Click
{
	Vector3 planeHitStart = HitPlaneLocation();
	Direction1 = planeHitStart - gizmo.worldPosition;
}
// On Update
{
	Vector3 planeHitEnd = HitPlaneLocation();
	Vector3 Direction2 = planeHitEnd - gizmo.worldPosition;

	float angle = GetAngleRadians(Direction1, Direction2);

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		// Rotate Entity ??? 
	}
}
```

An important factor for the rotation is accounting for rotations larger than 180 degrees since it will only get the smaller angle from both vectors. The solution is to check the cross product; the cross product will create a vector that is either parallel or inverse of the plane from the two vectors. This swap occurs when the degree is larger than 180.

All that's left is to use the dot product on the resulting cross product against the plane normal to see which direction it's facing.

```cpp
// [...]

Vector3 targetAxis = gizmo.[right,up, or forward];

float angle = GetAngleRadians(Direction1, Direction2);

Vector3 c = Vector3::Cross(m_dragStart, m_dragEnd);
float sign = c.Dot(targetAxis);
if (sign > 0)
	angle = -angle;

// [...]
```

Now that we have the correct change in angle, how do we rotate our entity? What we'll want to do is use the axis and the angle to create a rotation matrix that we will apply to the existing rotation matrices of our entities. Normally I'd use Quaternions for simplicity, but since I've opted not to use them for the tutorial, it's only fair that I stick with matrices. The formula for creating a rotation matrix from an axis and an angle can be found on the official rotation matrix wikipedia article.
Reference Link: https://en.wikipedia.org/wiki/Rotation_matrix#Rotation_matrix_from_axis_and_angle

You can also find a C++ implementation too at this link:
Reference Link: https://www.euclideanspace.com/maths/geometry/rotations/conversions/angleToMatrix/

With these references, you should be able to make your own MakeAngleAxisMatrix(const Vector3& axis, float radians); function for this tutorial.

```cpp
// On Update
{
	// [...]

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		selectedEntities[i].rotateAroundAxis(targetAxis, angle);
	}
}

void Entity::rotateAroundAxis(const Vector3& axis, float radians)
{
	m_rotationMatrix = Matrix4x4::MakeAngleAxisMatrix(axis, radians) * m_rotationMatrix;
	
	// Flag Entity's model matrix that its rotation has changed
}
```

A quick note, this will only work if the entity is an orphan. If the entity's rotation matrix is being affected by its parents model matrix, then the resulting rotation will end up being in a different direction. In order to circumvent the parents influence on our entity, we simply need to multiply the inverse of our parent's rotation matrix onto our current rotation matrix.

```cpp
void Entity::rotateAroundAxis(const Vector3& axis, float radians)
{
	m_rotationMatrix = Matrix4x4::MakeAngleAxisMatrix(axis, radians) * m_rotationMatrix;
	
	if (m_parent != nullptr)
	{
		m_rotationMatrix = m_parent->GetRotationMatrix().Inverse() * m_rotationMatrix;
	}
	
	// Flag Entity's model matrix that its rotation has changed
}
```

We also don't have to worry about the gizmo moving around thanks to the gizmo position being locked from Part 3a.

***

**Part 5. Snapping**

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66781134-88deed80-eea0-11e9-8f5e-f158373d4d70.gif">
</p>
<p align="center"><i>
Notice: I swear, I didn't just lower the framerate of the gif, the snapping is really working
</i></p>


As a bonus segment, we can add some snapping to both of our translation and rotation components. These would allow for more precise modifications when using the gizmo.

Adding a basic level of snapping is quite easy, we only need to apply the following formula to our translation logic.

```cpp
// Formula
result = round(result / snapAmount) * snapAmount
```

And for our code, we only need to apply this to drag amount to affect the resulting direction.

```cpp
// On Update
{
	// [...]
	
	float dragAmount = AxisRay.t - dragStart;

	// Fix for snapping
	if(gizmo.translateSnapping)
		dragAmount = round(dragAmount / gizmo.SnapAmount) * gizmo.SnapAmount;

	uint32_t count = selectedEntities.size();
	for(uint32_t i = 0; i < count; i++)
	{
		selectedEntities[i].setWorldPosition(gizmo.backupPositions[i] + AxisRay.direction * dragAmount);
	}
}
```

However, this code only works with the axis directions of our translation component. The plane component does not play ball quite the same way with snapping. You're free to try it yourself, but expect underwhelming results.

And for our final segment, the rotation snapping.
This can be done quite easily with the same formula onto the rotation radians. And if the resulting rotation is below the snapping amount, we ignore the rotation entirely.

```cpp
// On Update
{
	// [...]
	
	float angle = GetAngleRadians(Direction1, Direction2);

	Vector3 c = Vector3::Cross(m_dragStart, m_dragEnd);
	float sign = c.Dot(targetAxis);
	if (sign > 0)
		angle = -angle;
		
	if(gizmo.rotateSnapping)
	{
		// Fix angle to multiple of SnapAmount
		if (fabs(angle) > gizmo.rotatingSnapAmount)
		{
			angle = round(angle / gizmo.rotatingSnapAmount) * gizmo.rotatingSnapAmount;
		}
		// Don't rotate
		else
			break;
	}
	
	// [...]
}
```

<p align="center">
  <img width="720" height="480" src="https://user-images.githubusercontent.com/22376381/66781389-220e0400-eea1-11e9-940a-e456897ffa05.gif">
</p>

***

As an additional optimization, instead of rendering your Gizmo into 2 passes, you can reduce the workload of your GPU by combining both into 1 pass. This requires your FBO to use a multi render target and your fragment shader to output both the visuals and the color ID at the same time.

```glsl
// Vertex Shader [gizmoShader]
layout (location = 0) in vec3 m_position;

uniform mat4 ViewProjection;
uniform mat4 modelMatrix;

void main()
{
	gl_Position = ViewProjection * modelMatrix * vec4(m_position,1);
}

// Fragment Shader [gizmoShader]
layout (location = 0) out vec4 output_visual;
layout (location = 1) out vec4 output_colorID;

uniform vec4 myColor;
uniform vec4 colorID;

void main()
{
	output_visual = myColor;
	output_colorID = colorID;
}
```

Rendering Gizmo Code:
```cpp
{
	gizmoFBO->bind(); // An FBO for rendering to the colorIDTexture
		
	// Clear Depth to zero and Color to black
	glClearColor(0,0,0,0);
	glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
		
	gizmoShader->enable();
	gizmoShader->setUniformMatrix4("modelMatrix", gizmo.modelMatrix);
	gizmoShader->setUniformMatrix4("ViewProjection", Camera.getViewProjection());
	
	// X-axis Mesh
	gizmoShader->setUniform4f("colorID", uint_to_color4(1)); // ID = 1
	gizmoShader->setUniform4f("myColor", vec4(1,0,0,1)); // RED
	GizmoMesh[0]->Draw();
	
	// Y-axis Mesh
	gizmoShader->setUniform4f("colorID", uint_to_color4(2)); // ID = 2
	gizmoShader->setUniform4f("myColor", vec4(0,1,0,1)); // GREEN
	GizmoMesh[1]->Draw();
	
	// Z-axis Mesh
	gizmoShader->setUniform4f("colorID", uint_to_color4(3)); // ID = 3
	gizmoShader->setUniform4f("myColor", vec4(0,0,1,1)); // BLUE
	GizmoMesh[2]->Draw();
	
	// etc..
	
	gizmoShader->disable();
	
	gizmoFBO->unbind(); // Unbind the fbo
}
```

The only downside with this approach is that you'll need to extract the gizmo from the first render target and combine it into your gbuffer using in an additional pass as opposed to drawing directly to it.

***

And with that, your custom gizmo is complete.

Thank you for reading my guide on creating gizmos for your own cpp engine.

If you want to see a copy of my completed gizmo code in my own engine, You can find it right here.
https://github.com/incetents/VoxelEngine_V2/blob/master/VoxelEngine_V2/engine/rendering/Gizmo.cpp

Here is a list of all the resources in my article:
* https://stackoverflow.com/questions/3784263/converting-an-int-into-a-4-byte-char-array-c
* https://stackoverflow.com/questions/26196313/4-chars-to-int-in-c?rq=1
* https://stackoverflow.com/questions/7692988/opengl-math-projecting-screen-space-to-world-space-coords
* https://nelari.us/post/gizmos/
* https://www.scratchapixel.com/lessons/3d-basic-rendering/minimal-ray-tracer-rendering-simple-shapes/ray-plane-and-ray-disk-intersection
* https://en.wikipedia.org/wiki/Rotation_matrix#Rotation_matrix_from_axis_and_angle
* https://www.euclideanspace.com/maths/geometry/rotations/conversions/angleToMatrix/

Feel free to contact me at my email for any criticism/feedback about my wiki page:
emmanuel.lajeunesse@gmail.com

I hope you have a wonderful day :D

***