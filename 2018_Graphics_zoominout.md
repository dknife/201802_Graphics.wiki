``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
import random

angle = 0
fovy = 45.0

def drawStar(x,y, r) :
    glBegin(GL_POLYGON)

    for i in range(0, 10):
        rad = (2.0 * 3.141592 * i) / 10
        if i%2 == 0 :
            s = 0.5
        else :
            s = 1.0
        glVertex2f(s*r * cos(rad) + x, s*r * sin(rad) + y)

    glEnd()

def drawCircle(x, y, r, n = 10) :
    glBegin(GL_POLYGON)

    for i in range(0, n):
        rad = (2.0 * 3.141592 * i) / n
        glVertex2f(r * cos(rad) + x, r * sin(rad) + y)

    glEnd()


def myKeyboard(key, x, y) :
    global fovy
    if key == b',' :
        fovy -= 1
    if key == b'.' :
        fovy += 1

def myDisplay():
    # matrix 설정
    global angle, fovy

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    #glOrtho(-2,2,-2,2,-2,2)
    gluPerspective(fovy, 1.0, 0.1, 100.0)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    #glTranslatef(0, 0, -2)
    gluLookAt(0,0,2, 0,0,0, 0,1,0)
    # eyex, eyey, eyez, targetx, targety, targetz, upx, upy, upz
    glRotatef(angle, 0,1,0)
    angle = angle + 1


    glClear(GL_COLOR_BUFFER_BIT)

    glColor3f(1, 1, 0)
    drawCircle(0.5, 0.5, 0.125, 50)

    random.seed(1)
    for i in range(0,300):
        x,y = random.randint(0, 200), random.randint(0, 200)
        x = x /100.0 - 1.0
        y = y / 200.0
        r = random.randint(0,200) / 5500.
        drawStar(x, y, r)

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
    glClearColor(0, 0, 0, 1);

    glutKeyboardFunc(myKeyboard)
    glutIdleFunc(myDisplay)
    glutDisplayFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```