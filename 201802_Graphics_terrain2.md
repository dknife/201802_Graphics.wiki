``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import numpy as np

class QuadTerrain :

    def __init__(self):
        self.nV = 0
        self.mx =  100000000.0
        self.Mx = -100000000.0
        self.my = 100000000.0
        self.My = -100000000.0
        self.mz = 100000000.0
        self.Mz = -100000000.0

        self.nW = 0
        self.nH = 0
        self.dx = 90
        self.dz = 90



    def load(self, filename):

        with open(filename, "rt") as terrain :
            self.nV = int(next(terrain))

            self.verts = np.zeros(shape=(self.nV*3,), dtype='f')
            self.color = np.zeros(shape=(self.nV*3,), dtype='f')

            print(self.nV)
            for i in range(self.nV) :
                x,z,y = next(terrain).split()
                x = float(x)
                y = float(y) * 6
                z = float(z)
                self.verts[i*3:i*3+3] = [x,y,z]
                g = y/120.0
                if g > 1.0 : g = 1.0
                self.color[i*3:i*3+3] = [0.5*(1-g), g+0.5, 1-g]
                if x > self.Mx: self.Mx = x
                if x < self.mx: self.mx = x
                if y > self.My: self.My = y
                if y < self.my: self.my = y
                if z > self.Mz: self.Mz = z
                if z < self.mz: self.mz = z

        xLen, zLen = self.Mx - self.mx, self.Mz - self.mz
        self.nW = int (xLen / self.dx) + 1
        self.nH = int (zLen / self.dz) + 1

        self.nMeshParticles = self.nW*self.nH

        self.meshV = np.zeros(shape=(self.nMeshParticles, 3), dtype=np.float32)
        self.meshN = np.zeros(shape=(self.nMeshParticles, 3), dtype=np.float32)
        self.meshC = np.zeros(shape=(self.nMeshParticles, 3), dtype=np.float32)

        for i in range(0, self.nW):
            for j in range(0, self.nH):
                self.meshV[j * self.nW + i, 0] = self.mx + self.dx * i
                self.meshV[j * self.nW + i, 2] = self.mz + self.dz * j
                self.meshC[j * self.nW + i] = [0,0,1]

        for i in range(self.nV):
            v = self.verts[i*3:i*3+3]
            idxX = int ((v[0]-self.mx)/self.dx)
            idxZ = int ((v[2] - self.mz) / self.dz)
            print(idxX, idxZ)
            self.meshV[idxZ * self.nW + idxX, 1] = v[1]
            self.meshC[idxZ * self.nW + idxX] = self.color[i*3:i*3+3]

        self.computeMeshNormals()

    def computeMeshNormals(self):
        for i in range(self.nMeshParticles) :
            vL = self.vLeft(i)
            vR = self.vRight(i)
            vD = self.vDown(i)
            vU = self.vUp(i)
            u = vR-vL
            v = vU-vD
            N = np.cross(u,v)
            d = np.linalg.norm(N)
            N = N/d
            self.meshN[i] = N

    def vLeft(self, i):
        if i%self.nW > 0:
            return self.meshV[i-1]
        else :
            return self.meshV[i]

    def vRight(self, i):
        if i%self.nW < self.nW-1:
            return self.meshV[i+1]
        else :
            return self.meshV[i]
    def vUp(self, i):
        if i/self.nW > 0:
            return self.meshV[i-self.nW]
        else :
            return self.meshV[i]
    def vDown(self, i):
        if i/self.nW < self.nH-1:
            return self.meshV[i+self.nW]
        else :
            return self.meshV[i]




    def drawPoints(self):
        glEnable(GL_COLOR_MATERIAL)
        glPointSize(3)
        glEnableClientState(GL_VERTEX_ARRAY)
        glEnableClientState(GL_COLOR_ARRAY)
        glEnableClientState(GL_NORMAL_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.meshV)
        glNormalPointer(GL_FLOAT, 0, self.meshN)
        glColorPointer(3, GL_FLOAT, 0, self.meshC)
        glDrawArrays(GL_POINTS, 0, self.nW*self.nH)

    def drawMesh(self):
        return

```

### camera setting : lens
``` python
def myReshape(w, h):
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    myCam.setLens(60., aspRatio, 1., 1000000.)
    myCam.applyLens()
    glViewport(0, 0, w, h)
```
### camera setting : position
``` python
terrain = QuadTerrain.QuadTerrain()
terrain.load("data.txt")


x = (terrain.Mx + terrain.mx) / 2.0
y = (terrain.My + terrain.my) / 2.0
z = (terrain.Mz + terrain.mz) / 2.0
dx = terrain.Mx - terrain.mx
loc = np.array([dx * 0.5, terrain.My * 3, dx * 0.5])
tar, up = np.array([0.,0.,0.]), np.array([0.,1.,0.])
myCam = Camera.Camera(loc, tar, up)
```

### rendering mesh
``` python
    glTranslatef(-x, -y, -z)
    setLightPosition()
    terrain.drawMesh()
```