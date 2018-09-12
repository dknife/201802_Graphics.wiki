``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *



def myDisplay():
    glClear(GL_COLOR_BUFFER_BIT)

    glBegin(GL_LINE_LOOP)
    glVertex3f(0,0,0)
    glVertex3f(1,0,0)
    glVertex3f(1,1,0)
    glEnd()

    glFlush()
    return

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB)
    glutInitWindowSize(512,512)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"First GL")

    # clear color setting
    glClearColor(0, 0, 1, 1);
    glutDisplayFunc(myDisplay)

    glutMainLoop()


main(sys.argv)
```