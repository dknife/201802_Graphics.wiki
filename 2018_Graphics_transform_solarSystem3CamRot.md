#### Camera.py

``` python

from OpenGL.GL import *
from OpenGL.GLU import *
from math import *

import numpy as np


def rotate(v, angle, axis) :
    c = cos(angle)
    s = sin(angle)
    C = 1-c
    x,y,z = axis[0], axis[1], axis[2]

    R1 = np.array([x*x*C+c, x*y*C - z*s, x*z*C+y*s])
    R2 = np.array([y*x*C+z*s, y*y*C+c, y*z*C-x*s])
    R3 = np.array([z*x*C-y*s, z*y*C+x*s, z*z*C+c])

    return np.array([R1.dot(v), R2.dot(v), R3.dot(v)])


class Camera :

    def __init__(self):  # 생성자(constructor)
        self.loc = np.array([0.0, 0.0,  0.0])
        self.tar = np.array([0.0, 0.0, -1.0])
        self.up  = np.array([0.0, 1.0,  0.0])
        self.right = np.array([1.0, 0.0, 0.0])
        self.dir = np.array([0.0, 0.0, -1.0])
        self.asp = 1.0
        self.fov = 60.0
        self.near= 0.1
        self.far = 100.0

    def setCameraLoc(self, loc):
        self.loc = loc
        self.tar = self.loc + self.dir

    def setCamera(self, loc, tar, up):
        self.loc, self.tar, self.up = loc, tar, up

        self.dir = self.tar - self.loc
        l = np.linalg.norm(self.dir)
        if l > 0.0 :
            self.dir = self.dir / l

        l = np.linalg.norm(self.up)
        if l > 0.0 :
            self.up = self.up / l

        self.right = np.cross(self.dir, self.up)


    def setLens(self, fov, asp, near, far):
        self.fov, self.asp, self.near, self.far = fov, asp, near, far

    def applyCamera(self):
        gluLookAt(self.loc[0], self.loc[1], self.loc[2],
                  self.tar[0], self.tar[1], self.tar[2],
                  self.up [0], self.up [1], self.up [2])

    def applyLens(self):
        gluPerspective(self.fov, self.asp, self.near, self.far)


    def moveForward(self, step=1.0):
        self.tar += self.dir*step
        self.loc += self.dir*step


    def moveBackward(self, step=1.0):
        self.moveForward(-step)

    def moveForward(self, step=1.0):
        self.tar += self.dir * step
        self.loc += self.dir * step

    def moveBackward(self, step=1.0):
        self.moveForward(-step)

    def moveRight(self, step=1.0):
        self.tar += self.right * step
        self.loc += self.right * step

    def moveLeft(self, step=1.0):
        self.moveRight(-step)

    def zoomIn(self):
        self.fov *= 0.95

    def zoomOut(self):
        self.fov *= 1.05

    def turnRight(self, angle=0.01):
        self.right = rotate(self.right, -angle, self.up)
        self.dir = rotate(self.dir, -angle, self.up)
        self.tar = self.loc + self.dir

    def turnLeft(self, angle=0.01):
        self.turnRight(-angle)

    def turnUp(self, angle=0.01):
        self.up = rotate(self.up, angle, self.right)
        self.dir = rotate(self.dir, angle, self.right)
        self.tar = self.loc + self.dir

    def turnDown(self, angle=0.01):
        self.turnUp(-angle)

```

#### main.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math
import Camera
import numpy as np

angle = 0.0
myCamera = Camera.Camera()
loc = np.array([10.,10.,10.])
tar = np.array([0.,0.,0.])
up = np.array([0.,1.,0.])

myCamera.setCamera(loc, tar, up)
myCamera.setLens(60., 1.0, 0.1, 100.)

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

def key(k, x, y) :
    if k == b"w" :
        myCamera.moveForward()
    if k == b"s" :
        myCamera.moveBackward()
    if k == b"d" :
        myCamera.moveRight()
    if k == b"a" :
        myCamera.moveLeft()
    if k == b"," :
        myCamera.zoomIn()
    if k == b"." :
        myCamera.zoomOut()
    if k == b"q" :
        myCamera.turnLeft()
    if k == b"e" :
        myCamera.turnRight()
    if k == b"u" :
        myCamera.turnUp()
    if k == b"j" :
        myCamera.turnDown()


def disp() :
    global angle

    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    myCamera.applyLens()

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    myCamera.applyCamera()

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

    myCamera.setCameraLoc(
        np.array([10.0*math.cos(angle*0.01), 0, 10.0*math.sin(angle*0.01)]))

def main() :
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


if __name__ == "__main__" :
    main()
```