Project-Crime wiki!

Tänkte att vi kanske kunde skriva förklaringar på hur vi har gjort för att fixa olika saker (t.ex. kameran, ladda in objekt etc.). Så att om någon undrar hur någon del den inte var med och gjorde fungerar, så kan den kolla upp det här. 


From Max to Three.js is :

1. Model in max
2. Export mesh to OBJ in max -----> https://www.youtube.com/watch?v=Uc_nW-W1LOA
3. Convert OBJ to JSON model using the python exporter ----->
Save file and follow instructions
https://github.com/mrdoob/three.js/blob/master/utils/converters/obj/convert_obj_three.py 
(använd Terminal på Mac, för att hitta fil: cd /blablabla, blablabla finns under getinfo)
4. Import your model using THREE.JSONLoader.

