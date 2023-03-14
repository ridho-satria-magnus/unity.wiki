1. **Reduce Draw Calls**

* 1 mesh x 1 material = 1 draw call
* 3 mesh x 1 material = 3 draw calls

* 1 mesh x 2 material = 2 draw calls
* 3 mesh x 2 material each = 6 draw calls

_Solution = Combine meshes (its only help when meshes share same material)_


2. **Reduce Number of Material**
* ref:https://youtu.be/IrYPkSIvpIw?t=130
* ref:[what is material](https://www.foundry.com/insights/design/3d-materials-explained#:~:text=%E2%80%9CA%203D%20material%20is%20basically,%2C%20texture%2C%20transparency%20and%20reflectivity.)

3. **If object doesnt move than mark it as static**

4. **Use light map for Light**
* ref:https://youtu.be/vU3au56UV_E?t=516

5. **If using light map cause some object to dark, use lightStatic to spesific layer object**
* ref:https://youtu.be/vU3au56UV_E?t=645

full reference: https://www.youtube.com/watch?v=IrYPkSIvpIw