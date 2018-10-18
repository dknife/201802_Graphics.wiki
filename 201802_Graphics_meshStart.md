### Mesh.py
``` python

import numpy as np

class Mesh :

    def __init__(self):
        self.nV = 0
        self.nF = 0

    def load(self, filename):

        with open(filename, "rt") as mesh :
            self.nV = int(next(mesh))
            self.verts = np.zeros(shape=(self.nV*3,), dtype='f')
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

            print(self.v(3))
            print(self.f(1))


    def v(self, idx):
        return self.verts[idx*3:idx*3+3]
    def f(self, idx):
        return self.faces[idx*3:idx*3+3]


```

### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *

import numpy as np

import Mesh

myMesh = Mesh.Mesh()
myMesh.load("myMesh.msh")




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


def drawTris():

    v1 = np.array([0, 1, -1])
    v2 = np.array([-1, 0, 0])
    v3 = np.array([0, 1,  1])
    v4 = np.array([1,0,0])

    u = v2 - v1
    v = v3 - v1
    Nleft = np.cross(u, v)

    u = v3 - v1
    v = v4 - v1
    Nright = np.cross(u, v)


    n1 = Nleft + Nright
    n2 = Nleft
    n3 = Nleft + Nright
    n4 = Nright

    # 정규화
    n1 = n1 / np.linalg.norm(n1)
    n2 = n2 / np.linalg.norm(n2)
    n3 = n3 / np.linalg.norm(n3)
    n4 = n4 / np.linalg.norm(n4)


    glBegin(GL_TRIANGLES)

    glNormal3fv(n1)
    glVertex3fv(v1)
    glNormal3fv(n2)
    glVertex3fv(v2)
    glNormal3fv(n3)
    glVertex3fv(v3)


    glNormal3fv(n1)
    glVertex3fv(v1)
    glNormal3fv(n3)
    glVertex3fv(v3)
    glNormal3fv(n4)
    glVertex3fv(v4)

    glEnd()

def myDisplay():
    global time, l_position

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,1.5,2, 0,0,0, 0,1,0)

    time += 0.01

    setLightPosition()

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)



    drawTris()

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


### myMesh.msh
```
4
0.0 1.0 -1.0
-1.0 0.0 0.0
0.0 1.0 1.0
1.0 0.0 0.0
2
0 1 2
0 2 3
```