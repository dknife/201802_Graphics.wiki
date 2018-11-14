``` python

from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import numpy as np

class Mesh :
    def __init__(self):
        self.nV = 0
        self.nF = 0


    def load(self, filename):

        with open(filename, "rt") as mesh :

            # 정점 정보 읽기
            self.nV = int(next(mesh))
            print(self.nV)
            self.verts = np.zeros(shape=(self.nV*3,), dtype='f')
            self.norms = np.zeros(shape=(self.nV*3,), dtype='f')

            for i in range(self.nV) :
                x,y,z = (next(mesh)).split()
                self.verts[i*3: i*3+3] = [x,y,z]

            # 면 정보 읽기
            self.nF = int(next(mesh))
            print(self.nF)
            self.faces = np.zeros(shape=(self.nF*3,), dtype="i")
            for i in range(self.nF):
                i0, i1, i2 = (next(mesh)).split()
                i0 = int(i0)
                i1 = int(i1)
                i2 = int(i2)
                self.faces[i*3:i*3+3] = [i0, i1, i2]
                v0 = self.verts[i0*3:i0*3+3]
                v1 = self.verts[i1*3:i1*3+3]
                v2 = self.verts[i2*3:i2*3+3]
                N  = self.computeNormal(v0, v1, v2)
                self.norms[i0 * 3:i0 * 3 + 3] += N
                self.norms[i1 * 3:i1 * 3 + 3] += N
                self.norms[i2 * 3:i2 * 3 + 3] += N

            for i in range(self.nV) :
                N = self.norms[i*3:i*3+3]
                len = np.linalg.norm(N)
                N = N / len
                self.norms[i*3:i*3+3] = N

        print(self.verts)
        print(self.faces)




    def computeNormal(self, p0, p1, p2):
        u = p1 - p0
        v = p2 - p0
        N = np.cross(u,v)
        return N

    def drawPoints(self):
        glPointSize(3)
        glEnableClientState(GL_VERTEX_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawArrays(GL_POINTS, 0, self.nV)

    def drawSurface(self):
        glBegin(GL_TRIANGLES)
        for i in range(self.nF):
            idx = self.faces[i*3:i*3+3]
            v0 = self.verts[idx[0] * 3:idx[0] * 3 + 3]
            v1 = self.verts[idx[1] * 3:idx[1] * 3 + 3]
            v2 = self.verts[idx[2] * 3:idx[2] * 3 + 3]
            n0 = self.norms[idx[0] * 3:idx[0] * 3 + 3]
            n1 = self.norms[idx[1] * 3:idx[1] * 3 + 3]
            n2 = self.norms[idx[2] * 3:idx[2] * 3 + 3]
            glNormal3fv(n0)
            glVertex3fv(v0)
            glNormal3fv(n1)
            glVertex3fv(v1)
            glNormal3fv(n2)
            glVertex3fv(v2)
        glEnd()



    def drawLines(self):

        for i in range(self.nF):
            idx = self.faces[i*3:i*3+3]
            v0 = self.verts[idx[0]*3:idx[0]*3+3]
            v1 = self.verts[idx[1]*3:idx[1]*3+3]
            v2 = self.verts[idx[2]*3:idx[2]*3+3]
            glBegin(GL_LINE_LOOP)
            glVertex3fv(v0)
            glVertex3fv(v1)
            glVertex3fv(v2)
            glEnd()


    def drawPointsBuffer(self):
        glDisable(GL_LIGHTING)
        glEnableClientState(GL_VERTEX_ARRAY);
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawArrays(GL_POINTS, 0, len(self.verts))
        glEnable(GL_LIGHTING)

```