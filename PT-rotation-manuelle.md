Rotation Manuelle :

On souhaiite que l’utilisateur puisse lui-même indiquer l’angle de rotation qu’il désire.
Pour cela il doit d’abord saisir l’angle qu’il souhaite : 
angle =input("Entrez l’angle auquel vous souhaitez incliner l’image : ")
maintenant traiter la valeur :
angle=angle%360
if angle<0 :
	angle+=360
ensuite la tourner:
il faut importer: 
import PIL, os
from PIL import Image
picture= Image.open('imgchoisie.png')
picture=picture.rotate(angle, expand=True)
