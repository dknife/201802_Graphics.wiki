### myMesh.txt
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


    def drawPoints(self):
        glPointSize(10)
        glBegin(GL_POINTS)
        for i in range(self.nV):
            glVertex3fv(self.verts[i*3:i*3+3])
        glEnd()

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
myMesh.load("myMesh.txt")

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

    global time

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,3,1, 0,0,0, 0,1,0)


    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    setLightPosition()

    myMesh.drawPoints()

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