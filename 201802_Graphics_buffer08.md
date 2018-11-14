### cloth.txt , human.txt
```
you can download the mesh data from the main page of this class
```

### Mesh.py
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
            for i in range(self.nV) :
                x,y,z = (next(mesh)).split()
                self.verts[i*3: i*3+3] = [x,y,z]



            # 면 정보 읽기
            self.nF = int(next(mesh))
            print(self.nF)
            self.faces = np.zeros(shape=(self.nF*3,), dtype="i")
            for i in range(self.nF):
                i0, i1, i2 = (next(mesh)).split()
                self.faces[i*3:i*3+3] = [i0, i1, i2]

        print(self.verts)
        print(self.faces)


    def computeNormal(self, p0, p1, p2):
        u = p1 - p0
        v = p2 - p0
        N = np.cross(u,v)
        length = np.linalg.norm(N)
        N = N / length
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
            v0= self.verts[idx[0]*3:idx[0]*3+3]
            v1= self.verts[idx[1]*3:idx[1]*3+3]
            v2= self.verts[idx[2]*3:idx[2]*3+3]
            N = self.computeNormal(v0, v1, v2)
            glNormal3fv(N)
            glVertex3fv(v0)
            glVertex3fv(v1)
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

### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
import numpy as np
import Mesh

myMesh1 = Mesh.Mesh()
myMesh2 = Mesh.Mesh()
myMesh1.load("human.txt")
myMesh2.load("cloth.txt")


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
    gluPerspective(60, aspRatio, 1.0, 100000)
    glViewport(0, 0, w, h)



def myDisplay():

    global time

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(20,70,20, 0,50,0, 0,1,0)


    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    setLightPosition()

    time += 0.1
    glRotatef(time, 0,1,0)
    myMesh1.drawPoints()
    myMesh2.drawSurface()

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