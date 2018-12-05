``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import numpy as np
from PIL import Image

tex = [0,0]
time = 0.0

def loadImage(imageName) :
    img = Image.open(imageName)
    img_data = np.array(list(img.getdata()), np.uint8)
    return img.size[0], img.size[1], img_data

def setTexture(fileName, option):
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



def drawQuad(x,y,z) :
    glPushMatrix()
    glTranslatef(x,y,z)
    glBegin(GL_QUADS)

    #glTexCoord2f(0,0)
    glMultiTexCoord2f(GL_TEXTURE0, 0, 0)
    glMultiTexCoord2f(GL_TEXTURE1, 0, 0)
    glMultiTexCoord2f(GL_TEXTURE2, 0, 0)
    glVertex3fv([-1, 1, 0])

    #glTexCoord2f(0,1)
    glMultiTexCoord2f(GL_TEXTURE0, 0, 1)
    glMultiTexCoord2f(GL_TEXTURE1, 0, 3)
    glMultiTexCoord2f(GL_TEXTURE2, 0, 1)
    glVertex3fv([-1,-1, 0])

    #glTexCoord2f(1,1)
    glMultiTexCoord2f(GL_TEXTURE0, 1, 1)
    glMultiTexCoord2f(GL_TEXTURE1, 3, 3)
    glMultiTexCoord2f(GL_TEXTURE2, 1, 1)
    glVertex3fv([ 1,-1, 0])

    #glTexCoord2f(1,0)
    glMultiTexCoord2f(GL_TEXTURE0, 1, 0)
    glMultiTexCoord2f(GL_TEXTURE1, 3, 0)
    glMultiTexCoord2f(GL_TEXTURE2, 1, 0)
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
    global tex, time

    time += 0.001

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)

    glActiveTexture(GL_TEXTURE0)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glTranslatef(time, 0, 0)

    glActiveTexture(GL_TEXTURE1)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glTranslatef(0, time, 0)

    glActiveTexture(GL_TEXTURE2)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glTranslatef(-time, time, 0)

    glMatrixMode(GL_MODELVIEW)
    drawQuad(0,0,0)


    glFlush()

    return

def GLInit() :
    global tex

    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    tex = glGenTextures(3)

    glActiveTexture(GL_TEXTURE0)
    glBindTexture(GL_TEXTURE_2D, tex[0])
    setTexture("spheremap.jpg", GL_RGB)
    glEnable(GL_TEXTURE_2D)

    glActiveTexture(GL_TEXTURE1)
    glBindTexture(GL_TEXTURE_2D, tex[1])
    setTexture("texture.jpg", GL_RGB)
    glEnable(GL_TEXTURE_2D)


    glActiveTexture(GL_TEXTURE2)
    glBindTexture(GL_TEXTURE_2D, tex[2])
    setTexture("newspaper.jpg", GL_RGB)
    glEnable(GL_TEXTURE_2D)

    glMultiTexCoord2f(GL_TEXTURE1, 1, 0)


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