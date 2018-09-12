``` python


from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *



# opengl glut initialization
glutInit(sys.argv)

# window setting
glutInitDisplayMode(GLUT_SINGLE|GLUT_RGB)

glutInitWindowSize(1512,1512)
glutInitWindowPosition(100,100)
glutCreateWindow(b"First GL")



def myDisplay():
    return

glutDisplayFunc(myDisplay)

glutMainLoop()

```