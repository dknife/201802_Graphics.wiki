``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import numpy as np
from PIL import Image

time = 0

nTex = 5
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



def drawQuad(x,y,z, angle) :
    glPushMatrix()
    glTranslatef(x,y,z)
    glRotatef(angle, 0,0,1)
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
    glPopMatrix()

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)



def myDisplay():
    global time, texArr

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,5, 0,0,0, 0,1,0)

    time += 0.1


    glBindTexture(GL_TEXTURE_2D, texArr[0])
    drawQuad(-1, 1, 0, time)
    glBindTexture(GL_TEXTURE_2D, texArr[1])
    drawQuad( 1, 1, 0, time)
    glBindTexture(GL_TEXTURE_2D, texArr[2])
    drawQuad(-1,-1, 0, time)
    glBindTexture(GL_TEXTURE_2D, texArr[3])
    drawQuad( 1,-1, 0, time)

    glBindTexture(GL_TEXTURE_2D, texArr[4])
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)

    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_EYE_LINEAR)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_EYE_LINEAR)
    glPushMatrix()
    glTranslatef(-1,0,0)
    glRotatef(time, 1, 1, 1)
    glutSolidTeapot(0.7)
    glPopMatrix()

    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_OBJECT_LINEAR)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_OBJECT_LINEAR)
    glPushMatrix()
    glRotatef(time, 1, 1, 1)
    glutSolidTeapot(0.7)
    glPopMatrix()

    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glPushMatrix()
    glTranslatef(1,0,0)
    glRotatef(time, 1,1,1)
    glutSolidTeapot(0.7)
    glPopMatrix()

    glDisable(GL_TEXTURE_GEN_S)
    glDisable(GL_TEXTURE_GEN_T)

    glFlush()

    return

def GLInit() :
    global nTex, texArr

    texArr = glGenTextures(nTex)
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    setTexture(texArr, 0, "tile1.jpg", GL_RGB)
    setTexture(texArr, 1, "tile2.jpg", GL_RGB)
    setTexture(texArr, 2, "tile3.jpg", GL_RGB)
    setTexture(texArr, 3, "tile4.jpg", GL_RGB)
    setTexture(texArr, 4, "baboon.jpg", GL_RGB)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_TEXTURE_2D)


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