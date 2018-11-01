#### Mesh.py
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
            self.nV = int(next(mesh))
            self.verts = np.zeros(shape=(self.nV*3,), dtype='f')
            self.norms = np.zeros(shape=(self.nV*3,), dtype='f')

            print(self.nV)
            for i in range(self.nV) :
                x,y,z = next(mesh).split()
                self.verts[i*3:i*3+3] = [x,y,z]

            self.nF = int(next(mesh))
            self.faces = np.zeros(shape=(self.nF*3,), dtype='i')
            print(self.nF)
            for i in range(self.nF) :
                i0, i1, i2 = next(mesh).split()
                self.faces[i*3:i*3+3] = [i0, i1, i2]

        self.computeNormals()


    def computeNormals(self):
        # 면마다 법선을 계산한다.
        for i in range(self.nF) :
            idx = self.f(i)
            v0 = np.array(self.v(idx[0]))
            v1 = np.array(self.v(idx[1]))
            v2 = np.array(self.v(idx[2]))
            u = v1 - v0
            v = v2 - v0
            N = np.cross(u, v)
            self.norms[idx[0]*3:idx[0]*3+3] += N
            self.norms[idx[1]*3:idx[1]*3+3] += N
            self.norms[idx[2]*3:idx[2]*3+3] += N

        for i in range(self.nV) :
            n = self.norms[i*3: i*3+3]
            l = np.linalg.norm(n)
            self.norms[i * 3: i * 3 + 3] /= l
            print(self.norms[i*3: i*3+3])


    def v(self, idx):
        return self.verts[idx * 3:idx * 3 + 3]

    def f(self, idx):
        return self.faces[idx * 3:idx * 3 + 3]

    def n(self, idx):
        return self.norms[idx * 3:idx * 3 + 3]


    def drawPoints(self):

        glBegin(GL_POINTS)
        for i in range(self.nV) :
            glVertex3fv(self.v(i))
        glEnd()

    def drawFaces(self):

        for i in range(self.nF) :
            idx = self.f(i)
            glBegin(GL_TRIANGLES)
            glNormal3fv(self.n(idx[0]))
            glVertex3fv(self.v(idx[0]))
            glNormal3fv(self.n(idx[1]))
            glVertex3fv(self.v(idx[1]))
            glNormal3fv(self.n(idx[2]))
            glVertex3fv(self.v(idx[2]))
            glEnd()
```

#### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *

import numpy as np

import Mesh

mesh1 = Mesh.Mesh()
mesh2 = Mesh.Mesh()
mesh1.load("cloth.msh")
mesh2.load("human.msh")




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
    m_diffuse  = [1.0, 1.0, 0.0]
    m_specular = [1.0, 1.0, 0.0]
    m_shine    = [64.0]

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
    gluPerspective(60, aspRatio, 0.1, 100)
    glViewport(0, 0, w, h)



def myDisplay():
    global time, mesh1, mesh2

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(50,50,50, 0,50,0, 0,1,0)

    time += 1

    setLightPosition()

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    glRotatef(time, 0,1,0)
    mesh1.drawFaces()
    mesh2.drawFaces()

    glFlush()

    return

def GLInit() :
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)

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


### better rendering method
``` python

    def drawPoints(self):
        glEnableClientState(GL_VERTEX_ARRAY);
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawArrays(GL_POINTS, 0, len(self.verts))

    def drawBuffer(self):
        glEnableClientState(GL_VERTEX_ARRAY);
        glEnableClientState(GL_NORMAL_ARRAY);
        glVertexPointer(3, GL_FLOAT, 0, self.verts);
        glNormalPointer(GL_FLOAT, 0, self.norms)
        glDrawElements(GL_TRIANGLES, len(self.faces), GL_UNSIGNED_INT, self.faces);

        glDisableClientState(GL_NORMAL_ARRAY)
```