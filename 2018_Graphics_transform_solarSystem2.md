``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math


angle = 0.0

def drawPlanet(distance, angle, planetRadius, spin=0.0, slope=0.0) :

    glRotatef(slope, 1, 0, 0)
    glBegin(GL_LINE_STRIP)
    for i in range(0, 360):
        theta = 2.0 * 3.141592 * i / 360.0
        x = distance * math.cos(theta)
        y = distance * math.sin(theta)
        glVertex3f(x, 0, y)
    glEnd()

    glRotatef(angle, 0, 1, 0)
    glTranslatef(distance, 0, 0)
    glPushMatrix()
    glRotatef(spin, 0,1,0)
    glutWireSphere(planetRadius, 8, 8)
    glPopMatrix()


def disp() :
    global angle

    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50, 1.0, 0.1, 1000)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(10,20,60, 0,0,0, 0,1,0)

    # drawing

    # sun
    glColor3f(1,0,0)
    glutWireSphere(1.0, 20, 20)

    angle += 0.1

    #내행성
    # venus
    glPushMatrix()
    glColor3f(0.5, 0.5, 0.0)
    drawPlanet(5.0, 2.13*angle, 0.25, 0.0, 5)
    glPopMatrix()

    # earth
    glPushMatrix()
    drawPlanet(10.0, angle, 0.5, angle*33.33, -5)

    # moon
    glColor3f(1.0, 1.0, 1.0)
    drawPlanet(2.0, 14.231*angle, 0.1, slope=10)
    glPopMatrix()

    # 외행성
    # jupiter
    glPushMatrix()
    glColor3f(0.8,0.8,0.5)
    drawPlanet(20.0, 0.2312*angle, 0.5, slope=7.0)
    # 목달 1
    glPushMatrix()
    glColor3f(0, 0, 1)
    drawPlanet(4.0, 7.0*angle, 0.2, slope=30)
    glPopMatrix()
    # 목달 2
    glColor3f(0,1,1)
    drawPlanet(5.0, angle, 0.2)
    glColor3f(1, 0, 0)
    drawPlanet(2.5, 12.23*angle, 0.2, slope=-10)
    glPopMatrix()
    glFlush()


# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE|GLUT_RGB)
glutInitWindowSize(512,512)
glutInitWindowPosition(512,0)
glutCreateWindow(b"Test Window")

glClearColor(0, 0.0, 0.0, 0)


# register callbacks
glutDisplayFunc(disp)
glutIdleFunc(disp)

# enter main infinite-loop
glutMainLoop()

```