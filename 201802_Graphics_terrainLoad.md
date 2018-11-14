### Terrain.py

``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import numpy as np

class Terrain :
    def __init__(self):
        self.nV = 0
        self.mx =  1000000000.0
        self.Mx = -1000000000.0
        self.my =  1000000000.0
        self.My = -1000000000.0
        self.mz =  1000000000.0
        self.Mz = -1000000000.0


    def load(self, filename):

        with open(filename, "rt") as mesh :

            # 정점 정보 읽기
            self.nV = int(next(mesh))
            print(self.nV)
            self.verts = np.zeros(shape=(self.nV*3,), dtype='f')

            for i in range(self.nV) :
                x,z,y = (next(mesh)).split()
                x,z,y = float(x), float(z), float(y)
                self.verts[i*3: i*3+3] = [x,y,z]
                if x > self.Mx: self.Mx = x
                if x < self.mx: self.mx = x
                if y > self.My: self.My = y
                if y < self.my: self.my = y
                if z > self.Mz: self.Mz = z
                if z < self.mz: self.mz = z

            self.midX = (self.Mx + self.mx) / 2.0
            self.midY = (self.My + self.my) / 2.0
            self.midZ = (self.Mz + self.mz) / 2.0

        print(self.verts)


    def drawPoints(self):
        glDisable(GL_LIGHTING)
        glColor3f(1,1,1)
        glEnableClientState(GL_VERTEX_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawArrays(GL_POINTS, 0, self.nV)
        glEnable(GL_LIGHTING)

```

### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
import numpy as np

import Terrain

myTerrain = Terrain.Terrain()
myTerrain.load("data.txt")


l_position= [1.0, 1.0, 1.0, 0.0]
time = 0.0

def setLightPosition() :
    global l_position

    glLightfv(GL_LIGHT0, GL_POSITION, l_position)


def setLightAndMaterial():
    l_ambient  = [0.0, 0.0, 0.0]
    l_diffuse  = [1.0, 1.0, 1.0]
    l_specular = [1.0, 1.0, 1.0]

    m_ambient  = [1.0, 1.0, 1.0]
    m_diffuse  = [0.0, 0.0, 0.0]
    m_specular = [1.0, 1.0, 1.0]
    m_shine    = [8.0]

    # Light Setting
    glLightfv(GL_LIGHT0, GL_AMBIENT, l_ambient)
    glLightfv(GL_LIGHT0, GL_DIFFUSE, l_diffuse)
    glLightfv(GL_LIGHT0, GL_SPECULAR, l_specular)

    glMaterialfv(GL_FRONT, GL_AMBIENT, m_ambient)
    glMaterialfv(GL_FRONT, GL_DIFFUSE, m_diffuse)
    glMaterialfv(GL_FRONT, GL_SPECULAR, m_specular)
    glMaterialfv(GL_FRONT, GL_SHININESS, m_shine)


def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 1.0, 1000000)
    glViewport(0, 0, w, h)



def myDisplay():

    global time

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()

    gluLookAt(myTerrain.Mx, myTerrain.My * 3, myTerrain.Mz,
              myTerrain.midX, myTerrain.midY, myTerrain.midZ, 0,1,0)


    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    setLightPosition()

    myTerrain.drawPoints()


    glFlush()

    return

def GLInit() :
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_COLOR_MATERIAL)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)

    setLightAndMaterial()

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Let There Be Light")

    GLInit()

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)

```