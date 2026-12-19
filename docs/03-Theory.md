---
icon: lucide/graduation-cap
title: Theory
---
<script id="MathJax-script" src="https://unpkg.com/mathjax@3/es5/tex-mml-chtml.js"></script>
<script>
  window.MathJax = {
    tex: {
      inlineMath: [["\\(", "\\)"]],
      displayMath: [["\\[", "\\]"]],
      processEscapes: true,
      processEnvironments: true
    },
    options: {
      ignoreHtmlClass: ".*|",
      processHtmlClass: "arithmatex"
    }
  };

  document$.subscribe(() => {
    MathJax.startup.output.clearCache()
    MathJax.typesetClear()
    MathJax.texReset()
    MathJax.typesetPromise()
  })
</script>


# Racecar Aerodynamic Theory
!!! note
    This whole page has been written using the book **Race car aerodynamics** [^1] and summarising the points I think will be useful. I left out the chapter on wind tunnels and testing because 99% of it is more advanced than we will ever need. This page is by no means complete and is missing many concepts that I don't know how to summarise (e.g. sealing the floor). The idea is that people add concepts that helped them design a car to this page and the knowledge of everyone can continue on.


!!! warning
    If you download the textbook, make sure to open the PDF in your browser, otherwise you may get some issues

[^1]: J. Katz, Race Car Aerodynamics: Designing for Speed. Cambridge, MA, USA: Bentley Publishers, 1995. [Download Here](../files/Race_Car_Aerodynamics.pdf){ download }


## Overview of Aerodynamics in race cars

### Forces on a race car
![Forces on a Racecar](/images/racecar_forces.png){ width="50%" }  
Every race car has 3 primary forces: lift, drag and side force. Lift acts vertically, side force acts laterally and drag opposes the motion of the car. 

### Drag
The amount of drag something produces is very dependent on its shape.  
![Effect of airfoils on drag](/images/airfoil_drag.png "Effect of airfoils on drag"){ width="50%" }  
The image above shows two shapes; both shapes produce the same amount of drag even though the airfoil shape is 10 times bigger than the circular rod.

### Ground Effect
![Ground Effect](/images/ground_effect.png){ width="50%" }   
The effect of an airfoil's lift (or downforce in this case) increases with the proximity to the ground. This effect becomes particularly noticeable when the ground clearance goes below 1 chord length (straight-line distance from the leading edge to the trailing edge of the airfoil). This is the reason that having a smooth floor that mimics a wing shape has a large effect on the downforce of a race car. 
!!! note

    One thing to keep in mind when looking at other cars for inspiration is that the shape of a lot of race cars is dictated by arbitrary regulations rather than aerodynamic design decisions.

## Aerodynamic forces and terms

### Attached and separated flow
When the streamlines near the solid surface follow exactly the shape of the body, the flow is considered to be **attached**; if it does not follow the shape of the surface it is considered **separated**. Separated flow results in unsteady wake/turbulence, which results in a decrease in downforce on an airfoil and an increase in drag.  
![Attached and separated flow](/images/flow.png){ width="50%" }

### Laminar and turbulent flow
If the flow seems *"well organised"* and the flow lines are parallel to the direction of average velocity, the flow is called **laminar**. **Turbulent** flow will momentarily move in the other direction and look very unorganised. 

### Reynolds number
$$
Re = \frac{\rho V L}{\mu}
$$  
where:

| Symbol | Meaning | Units |
|---|---|---|
| $Re$ | Reynolds number | dimensionless |
| $\rho$ | Fluid density (air ≈ 1.225 at sea level) | kg/m³ |
| $V$ | Freestream velocity | m/s |
| $L$ | Characteristic length (e.g. car length) | m |
| $\mu$ | Dynamic viscosity of the fluid | Pa·s |  

The Reynolds number, when used for race cars, can quantify the product of speed times size. 

### Boundary Layer
The **Boundary Layer** is the region next to the surface where viscosity slows the flow. The air is at rest relative to the surface at the wall and returns to roughly the outer flow speed at $$\delta$$.  
![Boundary Layer](/images/boundary.png){ width="50%" }  

Implications: You want to avoid flow separation, especially on wings, diffusers and the rear bodywork, because it adds drag and costs downforce. It happens when pressure rises along the surface and the slow air in the boundary layer lacks the momentum to keep moving, so it reverses and detaches. So you should avoid overly sharp curvature, steep diffuser angles and overly aggressive wing angles. Where pressure conditions allow, a laminar boundary layer reduces friction, but where separation is a risk, a turbulent boundary layer is often worth the extra drag.

![Boundary Layer Schematic](/images/boundsch.png){ width="50%" }

### Bernoulli's Equation

$$
\frac{p}{\rho} + \frac{V^2}{2} = \text{Constant}
$$  
The Bernoulli equation describes the relation between air-speed and pressure. The value of the constant isn't important but can be used to compare velocity and pressure at different points.

### Venturi Tunnel
Bernoulli's Equation describes how a venturi tunnel improves the performance of a race car. The tunnel starts with a wide inlet funnel, taking in air (typically under the car) into a throat. This is the fastest and lowest-pressure point (also at the lowest point of the car) pulling the car down. The diffuser then angles upwards and out, recovering the pressure and helping draw more air into the floor. Lowering the car increases the downforce; however, if it is too low the flow chokes and separates. To improve this, sealing the edges of the floor means that the air cannot escape and it is more difficult to stall.

### Pressure coefficient
The pressure coefficient, $C_p$, is a dimensionless measure of the local static pressure on a body relative to the free stream:

$$
C_p = \frac{p - p_\infty}{\tfrac{1}{2} \rho V_\infty^2}
$$

where:

| Symbol | Meaning | Units |
|---|---|---|
| $C_p$ | Pressure coefficient | dimensionless |
| $p$ | Local static pressure | Pa |
| $p_\infty$ | Free-stream pressure | Pa |
| $\rho$ | Air density | kg/m³ |
| $V_\infty$ | Free-stream velocity | m/s |

For steady, incompressible, inviscid flow along a streamline, Bernoulli's equation reduces this to:

$$
C_p = 1 - \left( \frac{V}{V_\infty} \right)^2
$$

where:

| Symbol | Meaning | Units |
|---|---|---|
| $V$ | Local flow velocity | m/s |
| $V_\infty$ | Free-stream velocity | m/s |  


$C_p$ is a number that shows how the pressure at a point on the car compares with the free-stream pressure. A value of 1 is the highest (air brought to a stop), 0 matches the free stream, and values below 0 indicate suction, where the air is moving faster; the more negative, the lower the pressure. For downforce, we want low pressure below the car and higher pressure on top.

### Wakes and vortices

A wake is the region of disturbed air left behind a moving car. Behind bluff shapes, flow separation creates a low-speed, low-pressure, often unsteady wake that causes pressure in the form of drag. Lifting wings also leave a pair of counter-rotating trailing vortices (see below). A following car can use the wake to draft and reduce drag, but high-downforce cars often lose downforce and grip in this disturbed air.

![Vortex](/images/vortex.png){ width="50%" }  

A vortex is an organised, rotating flow, whereas a turbulent wake is a broad region of chaotic, slower-moving air left behind parts such as tyres or the rear bodywork. Because vortices are stable and predictable, you can use controlled vortices to help seal the floor edges, delay flow separation and steer tyre wake away from sensitive surfaces. A turbulent wake is much harder to control and usually means more drag and a poorer air supply to parts downstream.

### Force coefficients

#### Drag coefficient

$$
C_D = \frac{D}{\frac{1}{2}\rho V^2 A}
$$

It describes how draggy a shape is, largely independent of speed, with $A$ usually the frontal area. The actual drag force still rises with $V^2$. Typical values range from about 0.04 for a streamlined body to over 1.0 for open-wheel race cars.

| Drag source     | Typical contribution to $C_D$ |
|-----------------|-------------------------------|
| Skin friction   | 0.04 to 0.05                  |
| Cooling         | 0 to 0.06                     |
| Internal flow   | 0 to 0.05                     |
| Flow separation | 0 to 0.45                     |
| Lift-induced    | 0 to 0.60                     |

#### Lift coefficient

$$
C_L = \frac{L}{\frac{1}{2}\rho V^2 A}
$$

Negative $C_L$ means downforce. Basic car shapes usually produce positive lift.

| Lift source           | Typical contribution to $C_L$ |
|-----------------------|-------------------------------|
| Vehicle body          | 0.36 to -0.10                 |
| Wings                 | 0 to -2.0                     |
| Wing/body interaction | 0 to -2.0                     |

#### Side force

$$
C_Y = \frac{Y}{\frac{1}{2}\rho V^2 A}
$$

Side force acts laterally and matters mainly in strong crosswinds and when passing.

#### Variables

| Symbol | Meaning                  | SI unit |
|--------|--------------------------|---------|
| $D$    | Drag force               | N       |
| $L$    | Lift force               | N       |
| $Y$    | Side force               | N       |
| $\rho$ | Air density              | kg/m³   |
| $V$    | Free-stream air velocity | m/s     |
| $A$    | Reference (frontal) area | m²      |


## Airfoils and Wings

### Basic Definitions
Starting with basic definitions that we can use to define airfoils.  
![Airfoil_def](/images/airfoil_def.png){ width="50%" }   

| Symbol | Name | Meaning |
|---|---|---|
| $c$ | Chord length | Leading edge to trailing edge |
| $b$ | Span | Wing tip to wing tip |
| $S$ | Wing area | Planform (top view) area |
| $t$ | Maximum thickness | Thickest part of the airfoil |
| $t/c$ | Thickness ratio | Thickness relative to chord |
| $AR = b^2/S$ | Aspect ratio | Slenderness of wing ($b/c$ if rectangular) |
| $c_r$, $c_t$ | Root and tip chord | Chord at the wing centre and end |
| $\lambda = c_t/c_r$ | Taper ratio | How much the chord narrows |
| $\Lambda$ | Sweep angle | Backward or forward angle of the wing |
| $\Gamma$ | Dihedral angle | Upward tilt of tips (negative is anhedral) |
| $\alpha$ | Angle of attack | Angle between chord and oncoming air |
| $\alpha_{L0}$ | Camber angle effect | Extra effective angle due to camber |
| $h_e$ | End plate height | Height of plate at the wing tip |
| $c_l$, $c_d$ | Section coefficients | Lift and drag of the 2D airfoil |
| $C_L$, $C_D$ | Wing coefficients | Lift and drag of the 3D wing |
| $C_{L\alpha}$ | Lift slope | Change in lift per radian of $\alpha$ |

The shape of the pressure distribution is directly an outcome of the velocity distribution near the airfoil. 
![Airfoil Pressure Distribution](/images/pressure_dist.png){ width="50%" }   

### Airfoil Lift
The image below shows the lift of an airfoil versus the angle of attack $\alpha$ (in an *attached* flow field). You can see it is a linear increase with a slope of 2$\pi$. The more "curved" the airfoil is, the more lift it will produce. Calculation of $\alpha_{L0}$ is quite complicated. 
![Airfoil angle](/images/angleair.png){ width="50%" }  

For reliable and predictable airfoil performance, flow separation should be avoided. Leading edge stall is abrupt, typical of thin or sharp-nosed airfoils. Trailing edge stall is gradual, typical of thicker, cambered airfoils. Gradual stall is better than a sudden one because the downforce fades progressively. Your aim is to avoid large separation that causes stall, leaving some margin for error. Don't run a wing right at its stall angle, especially for components that will change angle a lot through the car's suspension travel. 

![Airfoil stall](/images/airfoil_stall.png){ width="50%" }  

### Airfoil Drag
A larger boundary layer increases the drag of an airfoil. When the boundary layer transitions from laminar to turbulent flow, this results in more viscous drag. A smoother, slower transition to the trailing edge will reduce the drag the airfoil produces. If your goal is maximum downforce, this will also result in more drag because the airfoil will need to change direction quicker. So depending on your goal (more downforce vs more drag) you can adjust your setup. You just need to make sure that your flow is not separating or stalling so that you don't induce drag that doesn't come with downforce.

![Airfoil drag](/images/drag-air.png){ width="50%" }  

### Effect of ground proximity

Ground effect is important for airfoils, and the image below can give you an idea of how the proximity to the ground affects the lift force of an airfoil.

![Ground Effect](/images/ge-2.png){ width="50%" }  

### Wingtip Vortices
2D simulations will overstate an airfoil's performance, so watch out for this when running 2D simulations and expecting them to translate to 3D. The 2D simulation assumes infinite length and so the drag from the vortices is not included in the L/D ratio. End plates help increase the effective aspect ratio, which adds downforce and reduces induced drag.

![Wing tip vortices](/images/wing-tip-vort.png){ width="50%" }  

Dive planes on the rear wing can also be used to increase the wing's effective aspect ratio, and improve the rear wing's performance during turning. These results will likely only be seen in a turning sim (or a simple yaw directional simulation), which is something I discussed with their aero lead at the 2026 comp. You can see them being used in the winning Monash Motorsport car in 2026 below. 

![Dive plane](/images/dive_plane.png){ width="50%" }  

!!! warning
    Not sure if "dive plane" is the correct term. Usually dive plane is referring to the whisker-like things on the front of racecars, but that is the terminology the Monash aero lead used.  

### Multi Element Wings

The idea behind multi-element wings is that you can use multiple sections of aerofoil to increase lift coefficients and delay flow separation longer than a single element could. It does this by increasing the speed of the airflow through the air coming through the slot gaps. This means you can run wings with a higher angle of attack and greater suction can be maintained. When designing a multi-element layout your objective is to find a combination of angles that produces the greatest useful downforce without causing excessive separation or drag. To do this you can vary the 

| Design parameter | Too Large | Too small | What to look for |
|---|---|---|---|
| Slot gap | Weakens element interaction; reduces slot effectiveness. | Restricts airflow through the slot. | Strong, well-directed slot flow. |
| Slot overlap | Can obstruct slot flow. | Weakens interaction between elements. | Smooth airflow from one element to the next. |
| Flap angle | Causes flow separation and increased drag. | Provides insufficient additional downforce. | Maximum angle before separation. |
| Flap/main chord ratio | Can cause excessive flap loading and drag. | Flap contributes little additional downforce. | Useful downforce without separation. |
| Number of elements | Increases drag, interference and complexity. | Limits maximum achievable downforce. | Best downforce-to-drag trade-off. |

## Aerodynamics and Vehicle Performance

### Center of pressure

### 
CLA
CDA

Using these calculations for lap time simulations

## Aerodynamics of the Complete Vehicle

### Flow over Wheels
The flow of air over the wheels of an open-wheel race car causes a lot of separation. The wheels' drag can dominate the drag coefficient of open-wheel cars when not covered properly. Covering them is not an option for us. Smooth rim covers can reduce wheel drag by about 16% (ref 3.9[^1]).

![Deflector Plate](/images/deflector_plate.png){ width="50%" }  

Deflector plates like those above can also be used to reduce the airflow into the front wheels and the drag produced by the air hitting the moving wheels. Other things can be used to do this too; for example, the Monash Motorsport 2026 comp car (along with Auckland University and others) just straight up uses a flat plate in front of the rear wheels (see below) to reduce the drag.

![Wheel Plate](/images/wheel_plate.png){ width="50%" }  

### Strakes
Strakes are small vertical or angled aerodynamic surfaces used to control and direct airflow around a race car. They can generate vortices that help guide airflow, improve airflow underneath the car and towards the diffuser, and reduce the likelihood of flow separation. By managing the airflow in these areas, strakes can improve the effectiveness of other aerodynamic components and help maintain consistent aerodynamic performance. However, they do not necessarily reduce drag themselves, as their effectiveness depends on their design and placement.

![Strakes](/images/strakes.png){ width="50%" }