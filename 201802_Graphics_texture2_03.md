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
        glPointSize(20)
        glEnableClientState(GL_NORMAL_ARRAY)
        glEnableClientState(GL_VERTEX_ARRAY)
        glNormalPointer(GL_FLOAT, 0, self.norms)
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawArrays(GL_POINTS, 0, self.nV)

    def drawSurface(self):
        glEnableClientState(GL_VERTEX_ARRAY)
        glEnableClientState(GL_NORMAL_ARRAY)
        glNormalPointer(GL_FLOAT, 0, self.norms)
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawElements(GL_TRIANGLES, self.nF*3, GL_UNSIGNED_INT, self.faces)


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
from PIL import Image

myMesh1 = Mesh.Mesh()
myMesh2 = Mesh.Mesh()
myMesh1.load("human.txt")
myMesh2.load("cloth.txt")


l_position= [1.0, 1.0, 1.0, 0.0]
time = 0.0

nTex = 2
texArr = None


def loadImage(imageName) :
    img = Image.open(imageName)
    img_data = np.array(list(img.getdata()), np.uint8)
    return img.size[0], img.size[1], img_data

def setTexture(texArr, idx, fileName, option):

    glBindTexture(GL_TEXTURE_2D, texArr[idx])
    imgW, imgH, myImage = loadImage(fileName)
    print(imgW, imgH, myImage)

    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB,
                 imgW, imgH, 0, option,
                 GL_UNSIGNED_BYTE, myImage)

    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MIN_FILTER, GL_NEAREST)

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
    gluPerspective(60, aspRatio, 1.0, 100000)
    glViewport(0, 0, w, h)



def myDisplay():

    global time, texArr

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(20,70,50, 0,50,0, 0,1,0)


    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    setLightPosition()


    time += 0.2
    glRotatef(time, 0,1,0)
    glColor3f(0.8,0.5,0)
    myMesh1.drawSurface()

    glBindTexture(GL_TEXTURE_2D, texArr[0])
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)

    glColor3f(0.9,0.9,0)
    myMesh2.drawSurface()

    glBindTexture(GL_TEXTURE_2D, 0)

    glFlush()

    return

def GLInit() :
    global texArr, nTex

    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_COLOR_MATERIAL)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)

    setLightAndMaterial()
    texArr = glGenTextures(nTex)
    setTexture(texArr, 0, "spheremap.jpg", GL_RGB)
    glEnable(GL_TEXTURE_2D)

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