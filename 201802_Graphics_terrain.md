### Terrain.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import numpy as np

class Terrain :

    def __init__(self):
        self.nV = 0
        self.mx =  100000000.0
        self.Mx = -100000000.0
        self.my = 100000000.0
        self.My = -100000000.0
        self.mz = 100000000.0
        self.Mz = -100000000.0


    def load(self, filename):

        with open(filename, "rt") as terrain :
            self.nV = int(next(terrain))
            self.verts = np.zeros(shape=(self.nV*3,), dtype='f')
            self.color = np.zeros(shape=(self.nV*3,), dtype='f')

            print(self.nV)
            for i in range(self.nV) :
                x,z,y = next(terrain).split()
                x = float(x)
                y = float(y)
                z = float(z)
                self.verts[i*3:i*3+3] = [x,y,z]
                g = y/120.0
                if g > 1.0 : g = 1.0
                self.color[i*3:i*3+3] = [0.5*(1-g), g, 1-g]
                if x > self.Mx: self.Mx = x
                if x < self.mx: self.mx = x
                if y > self.My: self.My = y
                if y < self.my: self.my = y
                if z > self.Mz: self.Mz = z
                if z < self.mz: self.mz = z



    def v(self, idx):
        return self.verts[idx * 3:idx * 3 + 3]


    def drawPoints(self):

        glEnableClientState(GL_VERTEX_ARRAY)
        glEnableClientState(GL_COLOR_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glColorPointer(3, GL_FLOAT, 0, self.color)
        glDrawArrays(GL_POINTS, 0, len(self.verts))

```