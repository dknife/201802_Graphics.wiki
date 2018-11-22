``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import numpy as np
from PIL import Image

time = 0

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



def drawQuad(x,y,z, angle) :
    glPushMatrix()
    glTranslatef(x,y,z)
    glRotatef(angle, 1,1,1)
    glBegin(GL_QUADS)
    glTexCoord2f(0,0)
    glMultiTexCoord2f(GL_TEXTURE1, 0, 0)
    glVertex3fv([-1, 1, 0])
    glTexCoord2f(0,1)
    glMultiTexCoord2f(GL_TEXTURE1, 0, 1)
    glVertex3fv([-1,-1, 0])
    glTexCoord2f(1,1)
    glMultiTexCoord2f(GL_TEXTURE1, 1, 1)
    glVertex3fv([ 1,-1, 0])
    glTexCoord2f(1,0)
    glMultiTexCoord2f(GL_TEXTURE1, 1, 0)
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

    glActiveTexture(GL_TEXTURE0)
    glBindTexture(GL_TEXTURE_2D, texArr[0])
    glDisable(GL_TEXTURE_GEN_S)
    glDisable(GL_TEXTURE_GEN_T)

    glActiveTexture(GL_TEXTURE1)
    glBindTexture(GL_TEXTURE_2D, texArr[1])
    glDisable(GL_TEXTURE_GEN_S)
    glDisable(GL_TEXTURE_GEN_T)



    drawQuad(0,0,0, 0)

    glFlush()

    return

def GLInit() :
    global nTex, texArr

    texArr = glGenTextures(nTex)
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)

    glActiveTexture(GL_TEXTURE0)
    setTexture(texArr, 0, "tile1.jpg", GL_RGB)
    glEnable(GL_TEXTURE_2D)

    glActiveTexture(GL_TEXTURE1)
    setTexture(texArr, 1, "baboon.jpg", GL_RGB)
    glEnable(GL_TEXTURE_2D)


    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)

    ### MEANINGLESS CALL TO AVOID "INVALID OPERATION" ERROR
    glMultiTexCoord2f(GL_TEXTURE1, 0, 0)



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