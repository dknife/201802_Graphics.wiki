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