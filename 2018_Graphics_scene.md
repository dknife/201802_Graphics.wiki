``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *


def drawCircle(x, y, r, n = 10) :
    glBegin(GL_POLYGON)

    for i in range(0, n):
        rad = (2.0 * 3.141592 * i) / n
        glVertex2f(r * cos(rad) + x, r * sin(rad) + y)

    glEnd()


def myDisplay():
    glClear(GL_COLOR_BUFFER_BIT)

    glColor3f(1, 1, 0)

    drawCircle(0.5, 0.5, 0.25, 50)


    glBegin(GL_QUADS)
    # 1st quad
    glColor3f(1.0, 0.0, 0.0)
    glVertex2f(-0.75,0.5)
    glVertex2f(-1.0, 0.25)
    glVertex2f(0, 0.25)
    glVertex2f(-0.25,0.5)

    glColor3f(0.0, 1.0, 0.0)
    # 2nd quad
    glVertex2f(-0.75,  0.25)
    glVertex2f(-0.75, -0.25)
    glVertex2f(-0.25, -0.25)
    glVertex2f(-0.25,  0.25)

    glEnd()

    glBegin(GL_TRIANGLES)
    # 1st quad
    glColor3f(0.0, 0.8, 0.0)
    glVertex2f(-0.25, -0.25)
    glVertex2f( 1.0, -0.25)
    glVertex2f( 0.75, 0.5)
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