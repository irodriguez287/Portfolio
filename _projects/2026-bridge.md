---
layout: project
title: Bridge Design
description: End of year engineering class project to demonstrate statics knowledge
featured: true  # change to true to always show this project on your home page
image: /assets/images/brpic2.png
imagealt:  Bridge
---
## Project Overview
The Ithaca community is planning to construct a lightweight pedestrian bridge across a
narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction.

I am responsible for the following:
1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry and dimensions of each
member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements.

## Design Requirements
![Provided Summary]({{ site.baseurl }}/assets/images/tab.png)
• The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load.

• The loading must be transferred symmetrically to the two longitudinal trusses.

• Include the self-weight of the truss members in your final design verification.

• Design must be rigid.

• Constructed from straight members connected by idealized pin joints.

• Symmetrical about the centerline of the bridge.


## Plan for Optimal Bridge
Firstly, I want to choose a specific truss design for the bridge. Then, I want to identify a material I think is suitable for the bridge and keep that constant for all my bridge scenarios. Then, the variables I'm looking to change for efficiency are going to be the height of the bridge and the member cross-sectional geometry.

## AI Consult for Initial Bridge Design
 Input: what type of truss bridge is traditionally most optimal for mid distances like 40 ft. 
 I initially wanted to do a camelback design or a parker style because I thought they were cooler looking, however, multiple other sources advised standard warren or pratt bridges were better for that distance. I went ahead and chose a warren bridge for my initial base design purely off of shape preference and familiarity with that truss.

## Designs & Approach

 I have decided on a Warren truss shaped bridge made from structural steel, as is typical and I don't want the weight addition of concrete. To simplify the optimization process and maintain a consistent basis for comparison, the material, configuration, span, and loading conditions are going to be held constant. I selected 2 design variables: truss height and member cross-sectional geometry. Three heights of 2.0, 2.5, and 3.0 meters are goig to be considered alongside solid cylindrical, hollow cylindrical, and hollow rectangular cross sections, which results in nine potential design configurations.

 Below are drawings of each as well as a basic FBD for my bridge design:

![Provided Summary]({{ site.baseurl }}/assets/images/des.png)


## Analysis & Calculations
![Provided Summary]({{ site.baseurl }}/assets/images/c1.png)
![Provided Summary]({{ site.baseurl }}/assets/images/c2.png)
![Provided Summary]({{ site.baseurl }}/assets/images/c3.png)
![Provided Summary]({{ site.baseurl }}/assets/images/c4.png)
![Provided Summary]({{ site.baseurl }}/assets/images/c5.png)
![Provided Summary]({{ site.baseurl }}/assets/images/a1.png)
![Provided Summary]({{ site.baseurl }}/assets/images/a3.png)
![Provided Summary]({{ site.baseurl }}/assets/images/b1.png)
![Provided Summary]({{ site.baseurl }}/assets/images/b2.png)
![Provided Summary]({{ site.baseurl }}/assets/images/b3.png)
![Provided Summary]({{ site.baseurl }}/assets/images/d1.png)
![Provided Summary]({{ site.baseurl }}/assets/images/d2.png)
![Provided Summary]({{ site.baseurl }}/assets/images/d3.png)
## Final Design

Based on the nine design iterations, Design A2 is the most weight-efficient configuration tested that satisfies all modeled structural requirements.inal My proposed final design consists of two identical Warren trusses with a span of 12 meters, a height of 2 meters, and a bridge width of 2 meters. All longitudinal truss members will utilize circular hollow steel componentss with an outer diameter of 38 mm. Under the required pedestrian loading and member self-weight, the design has a minimum yielding factor of safety of 6.76, a minimum Euler buckling factor of safety of 2.057, a max vertical deflection of 3.782 mm, and a combined longitudinal truss mass of 252.90 kg.
