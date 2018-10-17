#### Camera.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math
import numpy as np

class Camera :
    def __init__(self): # 생성자
        self.loc = np.array([0,0,0])
        self.tar = np.array([0,0,-1])
        self.up = np.array([0,1,0])

        self.dir = self.tar - self.loc
        l = np.linalg.norm(self.dir)
        self.dir = self.dir / l

        self.right = np.cross(self.dir, self.up)


        self.asp = 1.0
        self.fov = 60.0
        self.near = 1.0
        self.far = 1000.0

    # various methods
    def setLens(self):
        gluPerspective(self.fov, self.asp, self.near, self.far)

    def setCameraPosition(self):
        gluLookAt(
            self.loc[0], self.loc[1], self.loc[2],
            self.tar[0], self.tar[1], self.tar[2],
            self.up[0], self.up[1], self.up[2]
        )

    def moveForward(self, step = 1.0):
        self.loc = self.loc + self.dir * step
        self.tar = self.tar + self.dir * step

    def moveBackward(self, step = 1.0):
        self.moveForward(-step)


    def moveRight(self, step = 1.0):
        self.loc = self.loc + self.right * step;
        self.tar = self.tar + self.right * step;

    def moveLeft(self, step = 1.0):
        self.moveRight(-step)

```


#### main.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math

import Camera


angle = 0.0

myCam = Camera.Camera()

def drawPlanet(distance, angle, planetRadius, spin=0.0, slope=0.0) :

    glLineWidth(3)
    glRotatef(slope, 0, 0, 1)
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
    glLineWidth(1)


def key(k, x, y) :
    if k == b'w' :
        myCam.moveForward()
    if k == b's' :
        myCam.moveBackward()
    if k == b'd' :
        myCam.moveRight()
    if k == b'a' :
        myCam.moveLeft()

def disp() :
    global angle

    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    myCam.setLens()

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    myCam.setCameraPosition()

    # drawing

    # sun
    glColor3f(1,0,0)
    glutWireSphere(1.0, 20, 20)

    angle += 0.5

    #내행성
    # venus
    glPushMatrix()
    glColor3f(0.5, 0.5, 0.0)
    drawPlanet(5.0, 2.13*angle, 0.25, slope = 10 )
    glPopMatrix()

    # earth
    glPushMatrix()
    glColor3f(0,0.5,1.0)
    drawPlanet(10.0, angle, 0.5, angle*33.33, slope = -5)

    # moon
    glColor3f(1.0, 1.0, 1.0)
    drawPlanet(2.0, 14.231*angle, 0.1, slope = 90)
    glPopMatrix()

    # 외행성

    # jupiter
    glPushMatrix()
    glColor3f(0.8,0.8,0.5)
    drawPlanet(20.0, 0.2312*angle, 0.5, slope = -30)
    # 목달 1
    glPushMatrix()
    glColor3f(1, 1, 1)
    drawPlanet(4.0, 7.0*angle, 0.2, slope = 50)
    glPopMatrix()
    # 목달 2
    glColor3f(1,1,1)
    drawPlanet(5.0, angle, 0.2, slope = -90)
    glColor3f(1, 0, 0)
    drawPlanet(2.5, 12.23*angle, 0.2, slope = 50)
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
glutKeyboardFunc(key)

# enter main infinite-loop
glutMainLoop()

```