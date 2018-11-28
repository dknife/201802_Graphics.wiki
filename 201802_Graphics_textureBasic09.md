``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from PIL import Image
import numpy as np

texture1 = 0
texture2 = 0

time = 0.0

def PrepareTexture(fileName, option=GL_RGB) :

    texHandle = glGenTextures(1)
    img = Image.open(fileName)
    myImage = np.array(list(img.getdata()), np.uint8)
    imgW, imgH = img.size[0], img.size[1]

    glBindTexture(GL_TEXTURE_2D, texHandle)
    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW, imgH, 0, option,
                 GL_UNSIGNED_BYTE, myImage)
    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D,GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D,GL_TEXTURE_MIN_FILTER, GL_LINEAR)

    return texHandle


def drawQuad() :
    glBegin(GL_QUADS)
    glTexCoord2f(0,0)
    glVertex3fv([-1, 1, 0])
    glTexCoord2f(0,1)
    glVertex3fv([-1,-1, 0])
    glTexCoord2f(1,1)
    glVertex3fv([ 1,-1, 0])
    glTexCoord2f(1,0)
    glVertex3fv([ 1, 1, 0])
    glEnd()

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)



def myDisplay():
    global texture1, texture2, time

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,6, 0,0,0, 0,1,0)

    glBindTexture(GL_TEXTURE_2D, texture1)

    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_EYE_LINEAR)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_EYE_LINEAR)

    glPushMatrix()
    glTranslatef(-1.5, 0.0, 0.0)
    glRotatef(time, 1,1,1)
    glutSolidTeapot(0.75)
    glPopMatrix()

    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_OBJECT_LINEAR)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_OBJECT_LINEAR)
    glPushMatrix()
    glRotatef(time, 1, 1, 1)
    glutSolidTeapot(0.75)
    glPopMatrix()

    glBindTexture(GL_TEXTURE_2D, texture2)
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glPushMatrix()
    glTranslatef(1.5, 0.0, 0.0)
    glRotatef(time, 1, 1, 1)
    glutSolidTeapot(0.75)
    glPopMatrix()

    time += 0.1


    glFlush()

    return

def GLInit() :
    global texture1, texture2

    # clear color setting
    glClearColor(0, 0, 0, 1)

    glEnable(GL_TEXTURE_2D)
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)

    texture1 = PrepareTexture("texture.jpg", GL_RGB)
    texture2 = PrepareTexture("spheremap.jpg", GL_RGB)

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Texture")

    GLInit()

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```