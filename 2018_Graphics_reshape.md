``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *

def myReshape(w, h) :

    # 화면 가로세로비
    aspectRatio = float(w)/h

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    glOrtho(-aspectRatio, aspectRatio, -1, 1, -1, 1)
    glViewport(0,0, w,h)



def myDisplay():
    # matrix 설정

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()

    glClear(GL_COLOR_BUFFER_BIT)


    glColor3f(0.5, 0.5, 1.0)
    glBegin(GL_QUADS)
    # 2nd quad
    glVertex2f(-0.75,  0.75)
    glVertex2f(-0.75, -0.75)
    glVertex2f( 0.75, -0.75)
    glVertex2f( 0.75,  0.75)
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
    glClearColor(0, 0, 0, 1);

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```